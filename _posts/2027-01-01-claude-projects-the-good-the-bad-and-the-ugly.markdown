---
title: "Claude Projects: the good, the bad and the ugly"
image: /images/og/claude-projects-the-good-the-bad-and-the-ugly.png
description: "How Claude Code Projects work, shown with one ordinary task: threads, memory, auto-fix, routines, permissions and usage, with the good, bad and ugly sides."
date: 2027-01-01T13:00:00+01:00
excerpt: "When several AI agents work on one thing, somebody has to pass information between them. Claude Code Projects take over that job. We follow one ordinary task through a project, part by part, and note what is good, what is bad, and what stays hidden until it hurts."
tags:
  - ai
  - claude-code
  - productivity
published: true
---

Working with one AI agent is simple: we give it a task, wait, and read the answer. Bigger work doesn't fit into one conversation, so we open a second one, and then a third. From that moment, a lot of our time goes into passing information between them: what was decided, what is finished, and who is waiting for whom.

[Projects in Claude Code](https://code.claude.com/docs/en/claude-projects), now in public beta, give that job to Claude. We talk in one place, and Claude starts the agents, tells them what to do and collects the results. To see how that works, let's follow one ordinary task through a project: adding sign-in to an app. This map shows everything that takes part:

![A map of the project with eight numbered parts. We talk to the coordinator (1), which hands out work to a form thread, a docs thread and a server thread. Every thread gets the instructions, and cloud threads get the memory (2). The form thread opens and fixes a pull request on GitHub (3). A routine (4) starts a thread. The server thread runs on our computer (5). The project exchanges messages with another project (6). Checks on risky actions surround the threads (7). Everything draws on one usage limit (8).](/images/claude-projects-the-good-the-bad-and-the-ugly/map.svg){: width="900" height="560"}
{: .wide-chart tabindex="0"}

The map reads from left to right. We write to the **coordinator** (1), and it splits the work between **threads**, the agents that do it. What a thread knows at the start comes from instructions and memory (2), and its result goes to GitHub as a pull request (3). A thread can also be started by a routine instead of us (4), or run on our computer instead of the cloud (5). The whole project can exchange messages with another one (6). Around the threads are checks that can stop risky actions (7), and below everything is the usage limit of our Claude plan (8).

The rest of the post follows these numbers. Each part comes with three notes. **Good** is what works well. **Bad** is a cost that we can see. **Ugly** is a problem that stays hidden until it hurts.

## 1. The coordinator and its threads

The work starts with one message to the coordinator:

```text
Let's add sign-in to our app.
Build the form and the server part,
and write a short help page.
```

The coordinator answers small questions itself. This request is bigger, so it starts three threads: one each for the form, the server part and the help page. Each thread is a separate Claude session with a single task. It usually runs in the cloud and reports back when the task is done.

- **Good:** we follow one conversation instead of three, and work continues with the laptop closed.
- **Bad:** the coordinator sees what threads report, not every step they take. It is better at single tasks than at the big picture, so it is easy to lose track of where the work is going.
- **Ugly:** topics can mix in one long conversation, and a detail from one task can end up in another. The coordinator also works from [recent messages and memory](https://code.claude.com/docs/en/claude-projects#choose-models-and-let-claude-manage-context), so older details can get lost. It helps to name the topic, or to write in the thread itself.

The big picture can also get lost between the threads. The form thread builds a form that sends an email and a password. The server thread builds a server that expects a username and a password. Each of them did its task well and reports that it is done. But nobody was asked to check that the two fit together, so sign-in fails.

What helps is a fourth thread that works for the whole feature and not for one part of it. It signs in like a real user, finds the mismatch and reports it. Then the server part is changed to use the email, too.

## 2. Instructions and memory

The password reset comes next, and a new thread will build it. It can make the same mistake again, because a new thread starts fresh and doesn't see what was said in the earlier ones. Somebody has to tell it that people sign in with an email. A project has two places for such knowledge.

**Instructions** are the rules we write in the project settings, and every new thread gets them. **Memory** is the notes that Claude keeps along the way. Cloud threads get a list of these notes when they start, and open the ones they need. To add a note, we just say it:

```text
Remember: people sign in with
an email, not with a username.
```

- **Good:** we say something once, and later threads can use it.
- **Bad:** threads that are already running don't see new instructions.
- **Ugly:** without instructions, a project has to guess where its job ends. A passing remark, such as "one day we should redesign the settings", can turn into a task that nobody asked for.

So good instructions say what the project is for, and also what it is *not* for:

```text
This project is for the code
of our app.
The website is not part of it.
If a remark could be a task,
ask first.
```

## 3. Pull requests that fix themselves

Now the threads know the rules, and the code gets written. It reaches the app through a **pull request** on GitHub: a proposed change that is checked and reviewed before it goes in.

Usually we are the messenger here: a check fails or a reviewer asks for a change, and we carry the news back to the agent. In a project, a cloud thread watches its own pull request. When a check fails or a comment arrives, it wakes up and pushes a fix, or asks us if the request isn't clear. This is called **auto-fix**, and it needs the [Claude GitHub App](https://github.com/apps/claude) on the repository.

- **Good:** nobody has to keep checking an open pull request.
- **Bad:** every wake-up uses our plan.
- **Ugly:** a merge conflict [doesn't wake the thread](https://code.claude.com/docs/en/claude-code-on-the-web#how-claude-responds-to-pr-activity). If the form thread and the server thread change the same lines, one of the pull requests can sit there until we ask for a fix.

## 4. Routines

Sign-in works now, and it has to keep working. The libraries behind it get updates all the time, and somebody has to install them and check that nothing breaks. We could ask for that every week, but we don't have to. A [routine](https://code.claude.com/docs/en/routines), now officially a "scheduled task", is a saved prompt that starts by itself: on a schedule, on a GitHub event, or when another system calls it. We ask for one in the same conversation:

```text
Every Monday morning, update the
libraries, test the sign-in,
and open a pull request.
```

- **Good:** the result lands in the same project, next to the rest of the work.
- **Bad:** a routine runs without us, so the prompt has to say everything. If a run needs an approval, it waits.
- **Ugly:** "Succeeded" only means that the run ended without an error, not that the work was done. And with several projects, it is hard to remember which one a routine belongs to.

The first of these two problems is easy to miss. If the download of a library is blocked, the run updates nothing and can still count as succeeded. So it is worth opening a run from time to time, even when the list looks fine.

## 5. Threads on our own computer

Everything so far happened in the cloud, and the cloud can't reach everything. Our test database, for example, runs on our laptop. The same goes for a phone connected by cable or a server behind a company VPN. For such a task, a thread can run on our machine. We start this command in the folder with the code, leave it running, and tell the coordinator to use our computer:

```bash
claude remote-control
```

On Team and Enterprise plans, an owner has to allow this first.

- **Good:** the thread has our real files, tools and settings.
- **Bad:** the computer has to stay awake. When it sleeps, the thread pauses.
- **Ugly:** the project's memory isn't loaded there. This thread may not know that people sign in with an email, so important decisions are worth repeating in the task.

## 6. Messages between projects

The website that presents our app is not part of this project, as our instructions say. It lives in a project of its own, with its own threads and its own memory. It doesn't know what happens here, but we can pass it on:

```text
Tell my Website project that
sign-in is ready.
```

Claude asks before it sends the first message, and the answer comes back to the same conversation.

- **Good:** news can travel without copy and paste.
- **Bad:** on Team and Enterprise plans, an owner has to turn this on first.
- **Ugly:** we have to remember what lives where. A thread [can't move](https://code.claude.com/docs/en/claude-projects#limitations) to another project, and two projects can't be merged.

## 7. Permissions

By now the threads change code, start on their own and use our computer. What stops them from doing something harmful?

Asking us before every action would be safe but very slow. So threads usually run in [auto mode](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode): most actions go through without asking, while a second model checks the riskier ones and can block them. This is the dashed box on the map. When a thread does need our approval, it stops and waits for it.

- **Good:** most of the work goes on without interruptions.
- **Bad:** a "yes" to the coordinator doesn't count. We have to open the thread and answer there.
- **Ugly:** a repository can have its own safety rules, such as **hooks**, small scripts that can block a command. They [don't run in cloud threads](https://code.claude.com/docs/en/claude-projects#what-threads-pick-up-from-your-repositories). Branch protection on GitHub still works, so that is the place for hard limits. By default it [skips administrators](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), so in our own repository we have to include them.

## 8. Usage

Permissions limit what threads can do, and our plan limits how much. The coordinator, every thread, every wake-up and every routine draw on it. That is why the usage bar on the map lies below everything else. When the limit is reached, threads wait and, by default, continue after the reset.

- **Good:** nobody has to restart the work.
- **Bad:** several threads at once can use up a five-hour limit long before the five hours are over.
- **Ugly:** a long thread [reads its whole history again](https://code.claude.com/docs/en/costs#why-usage-climbs-in-a-long-session) with every step, so even a short question can be expensive, most of all after a long break. A new phase of work deserves a new thread.

## What the map doesn't show

The map has a place for every part of the work, but not for the question from part 1: where is the work going, and how far is it? Memory doesn't answer it, because old notes go out of date. The project's Overview lists the threads and shows which ones wait for us, but not the direction.

What could help is one short page, written for a person:

> - **Direction:** people can sign in and manage their account
> - **Now:** one thread is building the password reset
> - **Waiting on us:** choose the text of the reset email
> - **Next:** let people change their email
> - **Last checked:** Monday

Threads would update the page as they work, and a weekly routine would compare it with what is really going on. This is an idea, not a tested recipe, but a project already has the parts for it.

## Why not just use one session?

For a single task, one session is simpler and cheaper. A project makes sense when work keeps coming and splits into separate pieces, like the form, the server part and the help page. If the pieces depend on each other all the time, one session is the better choice again.

## Wrap-up

A project takes over the job from the beginning of this post: passing information between agents. The good part is work that moves without us. The bad part is a price we can see. The ugly part sits in the gaps: between threads, between projects, and between "every thread is done" and "people can sign in". Watching those gaps is still our job.

A good start is small: write short instructions, protect the main branch, send one task, and read what the thread did before sending more.

## Resources

- [Claude Code Projects documentation](https://code.claude.com/docs/en/claude-projects)
- [Scheduled tasks, formerly routines](https://code.claude.com/docs/en/routines)
- [Permission modes](https://code.claude.com/docs/en/permission-modes)
