---
title: "Saved isn't used"
description: "A Terraform provider sent a setting, the server stored it and sent it back, and every plan came out clean. The server never read it. Test where a value gets used, not where it gets saved."
date: 2026-12-04
pillar: technical
draft: false
---

Last month I reviewed a change that set two options on a job template in SemaphoreUI, the open-source tool that runs Ansible playbooks and Terraform from a web page. One option said "only run the tasks with this tag." The other said "only run on this host." The change applied cleanly. The next plan said nothing had changed. And the next run of the template kept running the whole playbook.

Nothing was broken in the usual sense. The provider sent the values. The server saved them. When Terraform read them back, they matched. Every check passed. The values were sitting in the wrong place, where nothing would ever read them.

## Two shapes for one name

SemaphoreUI has a field called `task_params` on two kinds of objects: templates and integrations. The API spec says both use the same nested shape, with the real options tucked under a `params` key. The Terraform provider's API client is generated from that spec, so it sent this:

```json
{ "task_params": { "params": { "tags": ["deploy"], "limit": ["web"] } } }
```

That shape is right for integrations. For templates, the server reads the options flat, one level up:

```json
{ "task_params": { "tags": ["deploy"], "limit": ["web"] } }
```

The server didn't reject the nested version. It stored it as is and handed it back on every read. So the provider wrote a value, read the same value back, compared the two, and saw no difference. As far as Terraform could tell, everything was in place.

Every template option this provider had ever sent through `task_params` had been ignored the same way.

## A round trip checks storage, not meaning

This is the part that stuck with me. Terraform's drift check is a round trip: write a value, read it back, compare. That proves the server kept your bytes. It doesn't prove anyone reads them.

The provider's own tests had the same blind spot. They checked Terraform's state after an apply, and that state came from the same read through the same generated client. The client read the nested shape, found the values right where it put them, and the tests passed. The tests agreed with the bug, because they asked the bug if it was working.

I wrote about a cousin of this a while back, in [Green isn't proof](/blog/green-isnt-proof/). A clean result answers the question the tool asked. This time the question was "does the server have my value?" The question I cared about was "does the server use my value?"

## Find the reader

The way out was to stop asking the writer and go find the reader. I looked at three places in the SemaphoreUI source:

- the struct the task runner loads a template's options into
- the code that turns those options into `--tags` and `--limit` on the command line
- the web form that shows and saves the same options

All three read the flat shape. The spec was the odd one out. When the docs and the code that runs disagree, the code that runs wins.

## Test from the reader's side

Before I changed any code, I wrote a test that looks at a template the way the server does. It skips the generated client, reads the raw response from the API, and checks the top-level key the runner reads. On the main branch, it failed:

```
server task_params.tags = null, want ["deploy","db"]
```

That failure was the point. A test I write for a bug should fail before the fix, or I haven't proved it can see the bug. The second commit made it pass. Then the full test suite ran against four versions of SemaphoreUI, and it passed on all of them.

## No fallback

It was tempting to make the provider read both shapes, old and new. I didn't. A fallback that quietly reads the nested shape would make old configs look healthy and keep them broken.

Instead, anyone who set these options with the old version will see an in-place update on their next plan. That isn't noise. That's the fix being applied, and the upgrade notes on the pull request say so in those words.

## When a dead setting wakes up

The part that needs the loudest warning wasn't tags or hosts. It was `auto_approve`.

A template can say that Terraform runs should apply without asking. With the old shape, that setting was ignored too. So anyone who set `auto_approve = true` on a template has had it doing nothing. Maybe they set it, saw nothing happen, and moved on. After the fix, it works. Every run of that template applies without stopping for approval. And a separate `plan = true` option on the same template doesn't hold it back, because SemaphoreUI ignores that one on templates.

That's the hard thing about fixing a silent bug. It can change behavior as much as a new feature does. A setting that has never done anything is still a setting, and someone chose it. So the upgrade notes name it plainly: which options start working, what they will do, and what to remove if you didn't mean it.

## The pattern

"Saved" and "used" are two different claims. A system that accepts your value, stores it, and gives it back has told you it kept it. Only the code that acts on it can tell you it's used.

Here's what I do now:

**Find the reader.** Before I trust a setting, I find the code that acts on it. Not the API docs, not the client, the code that runs.

**Test from the reader's side.** Check the raw shape the reader sees, not your own client's view of it. If your test goes through the same code as the bug, it will agree with the bug.

**Watch it act once.** After the change lands, run the thing and see if it did less. A tag filter that doesn't filter is easy to spot in the run log, and impossible to spot in a plan.

**Let the fix show.** Don't hide old, broken values behind a fallback. Let them surface as a change, and say why.

**Warn when a dead setting wakes up.** If a fix turns on something people set and forgot, treat it like a new feature. Tell them before it surprises them.

The fix is open for review on the public provider now. It's a small change in the end: one new type, two converters, and a test that looks where the server looks.

A clean plan told me Terraform and the server agreed. It never told me the server cared.
