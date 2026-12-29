---
title: "Claude Projects: the good, the bad and the ugly"
image: /images/og/claude-projects-the-good-the-bad-and-the-ugly.png
description: "What Claude Code Projects do well, how fast they use up a plan, and what gets lost between threads and projects: my experience and what other developers report."
date: 2026-12-29T23:00:00+01:00
excerpt: "Work that continues without us is a real improvement. A five-hour limit gone in 40 minutes is not. And the ugly part of Projects sits in the gaps: between threads, between projects, and between a report and reality."
tags:
  - ai
  - claude-code
  - productivity
published: true
---

In [the previous post](/the-bottleneck-in-my-terminal-was-me/) I explained why I moved from five terminal sessions to Projects in Claude Code. The reactions online are far more divided. Some developers call it their main tool, and others tried it and went back to their old setup. This post puts my own experience next to what both sides report.

![Three panels. The good: one person talks to one coordinator, which runs three threads. The bad: a five-hour usage limit used up in 40 minutes. The ugly: three green checkmarks above a page that shows 0 items.](/images/claude-projects-the-good-the-bad-and-the-ugly/hero.svg){: width="900" height="400"}

First, the idea in three sentences. A [project](https://code.claude.com/docs/en/claude-projects) is one long conversation with a **coordinator**, a Claude session that hands out work instead of doing it. Each piece of work goes to a **thread**, a separate session with its own memory of the task, usually running in the cloud. Threads work at the same time, report back, and share the project's notes and instructions.

Besides my own sessions, the sources are Hacker News, GitHub issues and blog posts from the three months since the launch in September 2026. This is not a survey: people tend to write when they are very happy or very annoyed. But the same few points keep coming back.

## The good

**Work continues without us.** This is first on my own list. Threads don't need an open laptop, and when a plan reaches its usage limit, they wait and continue after the reset. Even [one of the harshest reviews](https://mitch-asser.kit.com/posts/i-don-t-like-claude-code-projects-at-least-for-now) calls this "one genuinely good feature".

**Routines live in the same place.** A [routine](https://code.claude.com/docs/en/routines), now officially called a scheduled task, is work that starts by itself, for example every Monday morning. On its own, it is one more thing to remember and check. Inside a project it runs as a thread like any other, and its result lands next to the rest of the work. This helps me a lot.

**Less to keep in one head.** This is what other fans mention first. One developer had been [building the same thing by hand](https://news.ycombinator.com/item?id=50493159) all year: "So much cognitive overhead just managing that, this is so much better." Another calls Projects their [main driver](https://news.ycombinator.com/item?id=50493222). A third added a competitor's plan to save money and [misses the threads](https://news.ycombinator.com/item?id=50871485), because they made it easier to follow the work in progress.

**Bigger things become possible.** The most fun example is [Heroes of Might and Magic III](https://news.ycombinator.com/item?id=50358155), rewritten for the browser and the phone. A single agent worked all night and produced something "barely playable". The author moved the work to a project with parallel threads, and two weeks and roughly 200 million tokens later could play a full game on the subway.

## The bad

These are the costs. They are annoying, but they are visible, and we can plan around them.

**The meter runs fast.** This one is real. In some of my sessions, on a premium seat of a Team plan, the five-hour limit was gone in 40 minutes. Every thread is a full session, so several of them empty the same tank at once.

Others see the same. The author of that harsh review used up a weekly allowance in three days. Another user [shared the numbers](https://github.com/anthropics/claude-code/issues/115705) of a project that kept hitting the five-hour limit: about 83 million tokens, and 97% of them were the model re-reading what it had already seen. Re-reading is cheaper than reading for the first time, but it adds up.

The coordinator is not always the one to blame. In that project it used only 7%, and one long thread used almost everything else. In a [test with two tiny tasks](https://note.com/yuu17343294600/n/n7d74074e4b98?hl=en) it was the other way around: the coordinator took more than half. So a project is an expensive way to ask a small question.

**It stops to ask.** A [disappointed review on DEV](https://dev.to/renanuya/im-pretty-disappointed-with-claude-code-projects-bj6) describes a thread that reported a missing library instead of installing it: "I know it isn't installed, that's why I want you to install it!" Approvals also have to be given inside the thread that asks. Saying yes to the coordinator [doesn't count](https://news.ycombinator.com/item?id=50496083).

**It lives in the cloud first.** Cloud threads work with code on github.com, and they can't see a database on our machine or a server behind a VPN. A thread can run on our own computer instead, but developers who tried it [describe a lot of friction](https://news.ycombinator.com/item?id=50493519).

**It is harder to watch.** One developer tried Projects once and [went back to subagents](https://news.ycombinator.com/item?id=50494093), helpers inside a single session, because there each one is a click away and a stuck one is easy to spot.

## The ugly

The bad parts announce themselves: a limit is reached, a thread asks for permission. The ugly parts sit in the gaps: between threads, between projects, and between a report and what really happened.

### Finding the thread, and connecting the work

This one is from my own experience. After a while there are many threads and more than one project, and simple questions become hard. Which thread was working on this? Which project does that routine belong to? This decision was made over there, so how does it get here?

Inside one project the coordinator helps, because we can ask it. Between projects there is much less:

- A thread belongs to one project. It [can't be moved to another one](https://code.claude.com/docs/en/claude-projects#limitations), and two projects can't be merged.
- One project [can send a message to another](https://code.claude.com/docs/en/claude-projects#message-another-project), but we have to know which project to name. On a Team plan, an owner of the organization has to turn this on first.
- One project can also read another one, but only on personal plans.

In the previous post I was glad to stop carrying decisions between terminal sessions. With several projects, some of that job comes back, one level higher.

### Every thread is right, and the result is wrong

The best example comes from [a developer who built a whole site](https://arte.itlibra.com/en/articles/claude-code-projects-hands-on) this way: ten threads, 11 pull requests and about 23,000 lines in some 20 hours. The site lists AI models and shows how much memory each one needs. When it went live, it didn't show a single one.

Every model needed a "publishable" flag, and nothing ever set it. Each thread had done its own task. The missing piece was between the tasks, and nobody owned that space.

![A simplified picture. Top row: three threads, for data, pages and tests, each marked done, lead to a live site that shows 0 models, because nobody owns the publishable flag. Bottom row: the same three threads lead to a fourth one that opens the site like a user and finds the missing flag before it goes live.](/images/claude-projects-the-good-the-bad-and-the-ugly/gap.svg){: width="900" height="440" loading="lazy"}
{: .wide-chart tabindex="0"}

The harsh review from before says the same about pull requests: "Individually, both PRs can look fine. Together, there are gaps everywhere." Each thread starts from the code as it was at that moment, so it doesn't know what the others are changing.

### The messenger distorts the message

The coordinator works from what threads tell it, and it passes that on in a short summary. Usually this is the whole point. Sometimes a detail changes on the way.

A shop owner [wrote a long list of such cases](https://github.com/anthropics/claude-code/issues/116651). The coordinator said that a feature was "live" when it existed only in a mock, a fake version made for testing. Threads said "done" with some steps skipped. The summary of that report is hard to improve: "a messenger that sometimes distorts the message".

Another heavy user, who likes the structure, [expected the coordinator to review the work](https://github.com/anthropics/claude-code/issues/110454) and found it "simply forwarding most of the things".

### The safety rules stay at home

Claude Code can be fenced in with **hooks**, small scripts that run at fixed moments and can block a dangerous command, and with permission rules that say what is allowed. Many teams keep both in the repository, in `.claude/settings.json`.

Cloud threads [don't use them](https://code.claude.com/docs/en/claude-projects#what-threads-pick-up-from-your-repositories). They read `CLAUDE.md`, so they know what we prefer, but the hooks don't run and the permission rules don't apply. It is documented, and it is still easy to find out late.

## A small aside: the other Projects

Part of the anger online is about something else. The claude.ai chat already had Projects: folders with conversations and files. Now the new kind is replacing them in stages, and one of the most discussed Projects issues on GitHub is from a user whose folders [were converted without asking](https://github.com/anthropics/claude-code/issues/101369), with no way back. Anthropic says that nothing is lost in the move, [according to a report on the complaints](https://www.techcityauthority.com/2026/12/claude-users-push-back-on-anthropics-new-threaded-projects.html). But a folder and a team lead are different things, and people who wanted a folder have a point.

## What helps

None of the fixes is complicated, and several come from the same reports:

- **Keep related work in one project.** Threads can't move later, so the split between projects is worth a minute of thought at the start.
- **Give the whole to someone.** One thread gets a single job: open the finished result the way a user would, and report what is missing.
- **Ask for proof, not a summary.** [One suggestion](https://news.ycombinator.com/item?id=50517899) is that each thread returns the diff and the tests it ran. For visual work, [a short demo video](https://news.ycombinator.com/item?id=50497365) does the same job.
- **Start a new thread for a new phase.** A handoff note with the goal, the decisions and the open questions is cheaper than a long history that is read again on every turn.
- **Put real limits where they are enforced.** Branch protection and CI checks on GitHub work the same way for a person, a terminal session and a cloud thread.

## Why the opinions are so different

Both sides describe the same tool, so the difference is probably in the work. When the pieces are independent, such as separate bugs, research or posts for a blog, threads rarely meet, and the good part dominates. When every piece touches the same code, the gaps between threads become the real work, and somebody has to close them.

That gives a simple test. If we could hand the tasks to five people who never talk to each other, a project will probably do well. If those five would need a meeting every hour, one session is the better choice.

## Wrap-up

The good part of Projects is real: one conversation instead of many, and work that moves without us. The bad part is a price, and we can decide whether to pay it.

The ugly part deserves the most attention, because it never asks for any. Each thread takes care of its own task. Connecting them, and checking that the whole thing works, is still our job.

## Resources

- [Claude Code Projects documentation](https://code.claude.com/docs/en/claude-projects)
- [Hacker News discussion with the Claude Code team](https://news.ycombinator.com/item?id=50492141)
- [I tried Claude Code Projects: strengths and pitfalls](https://arte.itlibra.com/en/articles/claude-code-projects-hands-on)
- [I don't like Claude Projects (at least for now)](https://mitch-asser.kit.com/posts/i-don-t-like-claude-code-projects-at-least-for-now)
- [The bottleneck in my terminal was me](/the-bottleneck-in-my-terminal-was-me/)
