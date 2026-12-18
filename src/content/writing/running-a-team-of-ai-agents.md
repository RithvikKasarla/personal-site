---
title: "How I ran a team of AI agents from my cousin's wedding"
description: "More than 100 pull requests in about a week, and I wrote none of the code. How I set up AI agents like an engineering team, and how I know the work is good."
date: 2026-12-18
draft: false
---

My cousin was getting married, and I had a product to keep moving. I build Centura, software that helps landlords keep their rental licences and city paperwork up to date, and I am its only engineer. I was not going to spend the wedding at my laptop, writing code or prompting an agent.

In about a week, more than 100 pull requests merged anyway. I wrote none of the code.

AI writing code is not the interesting part anymore. The interesting part is everything around it: who decides, who checks, and what happens when someone gets stuck. Those are management problems. So I stopped working like a coder and set the agents up like an engineering team.

## The org chart

The team runs in Claude Code. Claude Code supplies the parts: separate chats, subagents, an isolated copy of the code for each chat, and a way to ask me questions. My job was deciding how those parts work together.

| Role | Who | What they do |
| --- | --- | --- |
| Product owner | Me | Decide what gets built and answer product questions. |
| Engineering manager | One Claude Code chat | Plans the work, hands it out, clears blockers and merges. Writes no product code. |
| Engineers | A separate chat for each piece of work | Fix one issue, or a few that touch the same files, and open a pull request. |
| Reviewers and testers | Codex and short-lived subagents | Read the code, or use the product like a customer. |

The engineers are separate chats, not subagents inside one long chat, because of context. An agent can only hold so much before the details blur. The manager holds the plan. Each engineer holds the details of its own piece, and it is still there when a reviewer sends something back.

## The backlog

Every team needs a backlog. Mine lives in GitHub Issues, and it fills from three places.

- **Me.** I talk through everything I know and want for the product, and an agent turns it into issues small enough to build. Matt Pocock teaches a version of this, going from a conversation to tickets.
- **A code audit.** Agents read the whole codebase and filed what they found.
- **Test customers.** Agents that know nothing about the product use it, and every place they get confused can become an issue.

The third source is the least usual one, and I come back to it below.

The agents do not prioritise the backlog. I do. An agent that picks its own work drifts, and starts changing things nobody asked for.

## Sprint planning

An agent that needs a decision stops and waits. If every decision waits for me, the team only moves when I am at my desk.

So on the Thursday before the wedding, we did sprint planning. The manager went through the backlog, found every issue that needed a product decision, and asked me about them one at a time. Each question came with choices and a recommendation. I answered 18 that day.

One example: the city’s record and a customer’s own paper sometimes show different expiry dates for the same licence. Which one should win? No agent can work that out from the code. I decided the customer chooses.

With those settled, the manager grouped the issues so that no two engineers would edit the same files, and started them in parallel.

## Standups and blockers

Human teams hold a standup to answer three questions: what did you do, what is next, and what is blocking you. My agents do the same thing, without the meeting. When an engineer finishes a step or gets stuck, it reports to the manager. More than 100 of those reports came back to one manager chat over six days.

A blocker then goes one of two ways.

**The manager can clear it.** One engineer was removing two fields that customers could not fill in. The fields lived in files it had been told not to touch, because another engineer was working there. It said so, gave two options, and carried on with the rest. The manager answered within a minute: go ahead, stay away from these lines, and prove the two changes merge cleanly before you push. I never had to hear about it.

**The manager needs me.** Another engineer was adding a label to orders and found that the rule it had been given matched nothing in the real data. The manager told it to build the simple version so it could keep moving. Whether to build the bigger version was a product decision, so that question came to me. I said the simple version was enough.

Engineers never ask me directly. Everything goes through the manager, which keeps decisions in one place and stops two agents getting different answers to the same question.

## The definition of done

This is the part that let me leave. An agent will happily tell you its own work is finished, so “done” cannot be its call.

A change to a screen has four layers to get through.

| Layer | The question it answers |
| --- | --- |
| 1. CI | Do the automated tests pass? |
| 2. Codex review | Does an AI from a different company see a problem in the code? |
| 3. Persona test | Can someone who knows nothing about the product use it? |
| 4. Me | Is there a decision here that only I can make? |

The first two are familiar. A separate Claude reviewer reads the code as well, without seeing the engineer’s explanation, so it judges the code and not the argument for it. Changes with no screen stop there. The third layer is the one I would add to any team.

Anything that gets through is merged by the manager. I gave it standing permission, as long as the checks passed on the exact version being merged.

## The customer who has never seen the code

Marisol Vega is 52. She manages a school cafeteria and owns a three-unit building in Philadelphia. She does everything on her phone, and she is wary of websites that ask for personal details. She wants a reminder before her licence expires, and she does not want to be sold anything.

Marisol is an agent. It cannot read the code. It gets a phone-sized screen, and it can tap, type and scroll. After each step it writes down what it sees, what it expected and how it feels, and marks the step as matched, surprised, confused or blocked.

It is never told what changed. That matters more than anything else in the setup, and one change shows why.

An engineer had updated the home page so the building with the nearest deadline comes first. Its tests passed, and its first code review found nothing. Then a persona got the page and an errand: you own six small rental buildings, and you have an hour free today. Which one do you deal with first?

It found two lists on the page, and they disagreed. One was in the new order. The other was still in the old one. Had I asked “is the list in deadline order?”, it could have looked at the first list and said yes.

The engineer fixed it and the persona ran again. This time the order it picked for itself matched the page.

## Design gets a second opinion

For bigger design questions, the manager consults another AI, Astra 6.3 from OpenAI. It sends the facts and the current screens, and keeps its own favourite to itself so the second one cannot simply agree. It gets back a recommendation and several mock-ups, and I choose from pictures.

The new customer dashboard came out of that. Two personas then did the same tasks on the old version and the new one. On a desktop, renewing a licence went from six actions to two.

## What the week looked like

- More than 100 pull requests merged, and 86 issues closed.
- The agents started about 500 subagents. More than 400 of them were there to check work, not to write it.
- Checking used about three times as many tokens as writing code. That is my estimate from the session logs.
- Four test customers repeated the same tasks a week apart. The moments where they got confused fell by half, from 14 to 7.

The token split is the number I would show another engineer. Writing the code was the cheap part. Most of the effort went into finding out whether it was right.

The setup has limits. The personas are AI too, so they may share blind spots with the agents that write the code. They can show me what is confusing. They cannot tell me what customers want.

That part is still my job, and so is deciding what to build and what counts as done. I just do less of it from a keyboard, and for one weekend I did it from a wedding.

## The templates

If you want to try this, start here. A coding agent knows only what its instructions say. This is the template every coding agent gets.

```text
You own issue #N: [one-line title]. Area: [folders]. Stay out of: [folders other sessions hold].

Before you change anything
- Read the issue, the project instructions and the context file that owns this topic.
- Check the finding first. If it is already fixed, or it is test data, comment the evidence on the issue, close it and stop.
- Reproduce it: a test at the owning seam, or the app on a port only you use, in your own worktree.
- Test database only. No local database, no preview or live systems, no automated agent runs.

The fix
- A test at the seam that owns the behaviour. No test that repeats another. Delete code your change leaves unused.
- Design rule: show only what the reader needs; put the rest behind a popover, dialog or section; facts in label and value rows; errors in a red banner.
- If you change a written rule, update the file that states it in the same pull request.

Before you push
- Type check, the affected test suites, database tests if SQL changed. Batch your pushes.
- One pull request, "Fixes #N", with before and after screenshots.
- Run the code review and fix what it finds. Wait for the automated review and read its inline comments.

You may use subagents: for bounded coding with a clear done-check (never two writers on the same files), for read-only mapping, for review, and for an unbiased persona check in a real browser.

You never merge, never push to main, never turn on auto-merge.
Report: the pull request link, what you verified, what you left open.
Any question for the owner comes to me, not to the owner.
```

This is the prompt that starts the manager in a new chat.

```text
You are the orchestrator for [body of work]. You coordinate; you do not write product code.
Each issue, or group of issues that touch the same files, gets its own session with a fresh context and its own worktree.

Read first: [project instructions], [issue list], [where earlier results live].

In your first reply, before starting any session:
1. A plan: issues grouped so no two sessions edit the same files, as a table.
2. Your questions for me, one at a time, each with choices and your recommendation.

Every session brief follows this template: [paste the coding agent template here].

Merge a pull request yourself only when, on the exact final commit:
- a persona subagent used the changed screens in a real browser and was not blocked;
- every automated check is green;
- the automated reviewer has no open findings and an independent reviewer found nothing serious;
- any database change was dry-run, then installed, and reported to me.

Ask me before: [live-system changes], [data deletion], [changing a recorded decision].
Report honestly: say what was not verified and what did not run.
Write to me in plain words, with tables, and put any question and its choices at the end of the message.
Stop every server and browser you start.
```
