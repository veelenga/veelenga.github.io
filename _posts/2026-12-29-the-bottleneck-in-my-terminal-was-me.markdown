---
title: "The bottleneck in my terminal was me"
image: /images/og/the-bottleneck-in-my-terminal-was-me.png
description: "Why running five Claude Code sessions in a terminal is hard, and how Claude Code Projects use a coordinator and threads to track work and say what needs a person."
date: 2026-12-29T21:00:00+01:00
excerpt: "After ten years in a terminal, an AI agent that lived there felt perfect. Then one session became five, and I became the slowest part. What a coordinator changes, what it costs, and what is left for the CLI."
tags:
  - ai
  - claude-code
  - productivity
published: true
---

I have worked in a terminal for more than ten years, with tmux, Vim, Emacs and a pile of small tools around them. So when Claude Code arrived as a CLI, I was super excited: an AI agent in the place where I already did everything else.

Then one session became two, and two became five. That is where it stopped. I could rarely keep more than four or five sessions going, and the reason wasn't the terminal or the model. The bottleneck was me.

![Two ways to run five agents. On the left, a person is connected to five terminal sessions, one line to each. On the right, the person has one line to a coordinator, and the coordinator is connected to five threads.](/images/the-bottleneck-in-my-terminal-was-me/hero.svg){: width="900" height="400"}

## Where it got hard

**Keeping track of what needs attention.** Every session ends with a question. Should this pull request be merged? Is there anything left to do? A session had to live until its work was merged, and then came the paperwork: save the notes, define the next steps. I wrote a few skills to speed this up, but remembering to do it was still my job.

**Seeing the result.** A terminal is great at text, but a lot of the work isn't text. I built [preview skills](/introducing-preview-skills/) to open CSV and Markdown files in the browser, and more skills to attach screenshots and GIFs to pull requests. They helped, but each one was a way out of the terminal.

**Coordinating the sessions.** Sessions didn't know about each other. If one made a decision that another one needed, I had to carry it across.

**Switching context under pressure.** A blocked session waits for an answer, and I didn't want sessions living in my terminal for days. So there was always a small push to go and unblock the next one as soon as possible, whatever I was doing at that moment.

None of this is a complaint about the CLI. It does its job well. But running five agents is a different job from running one: it is closer to managing a small team, and I was doing that by hand.

## A coordinator in the middle

A small team doesn't work by having one person stand behind every desk. It has a lead: we say what we need, the lead hands out the work, and we hear back when something is done or stuck.

That is the idea behind [Projects in Claude Code](https://code.claude.com/docs/en/claude-projects), in public beta since September 2026. We talk to one conversation, the **coordinator**. For each piece of work it starts a **thread**, a separate session that does the job and reports back. By default threads run in the cloud, not on our machine.

![A person sends one message to the coordinator, which starts several threads at the same time. Each thread produces a pull request, a document or a page and reports back. The coordinator and the threads share memory and instructions.](/images/the-bottleneck-in-my-terminal-was-me/coordinator.svg){: width="900" height="470" loading="lazy"}

The important part is what the coordinator doesn't do. It hands the work out instead of doing it, and it sees what threads report, not every step they take. That keeps its attention on the whole list instead of one task.

Back to the four problems:

- **What needs attention** is now a list the coordinator keeps for us. A thread can keep watching its pull request, so nobody has to keep a session alive for it.
- **Results** arrive as something to look at: a pull request, a document, a page with images.
- **Coordination** has an owner. While one thread was working on my [Strava KOM post](/how-to-take-a-strava-kom/), I sent a new idea to the main conversation, and the coordinator passed it to the right thread. Decisions saved to the project's memory reach later threads too.
- **The pressure** drops, because a cloud thread can wait. It doesn't hold a terminal window or need the laptop open, and an answer can come from a phone.

## "Needs you"

The best example is a plain status update. This one comes from another project of mine, with four threads open:

![A status update from the coordinator. One thread is done, two are still working, and one is under Needs you: merge a pull request if its checks are green.](/images/the-bottleneck-in-my-terminal-was-me/coordinator-status.png){: width="1676" height="834" loading="lazy"}

Four threads, and only one of them needs a person. The request is specific: merge this pull request if its checks are green. What comes next is there too: another update after the next spacewalk.

In the terminal, I had to build this list myself: go through the tabs, remember what each session was about, and work out which one was waiting for me. Here the first sentence already says it. The two threads still working can be left alone, and the finished one is closed.

That takes care of most of the tracking and a good part of the pressure. The question is no longer "which session am I blocking?" but "is there anything under *Needs you*?"

## But wait, why not one long session?

If the trouble is too many sessions, one big session looks like the simple fix. But a session has a limited context, the text a model can keep in mind at once, and everything it reads goes in there. Mix five tasks together and the early ones fade.

Threads each get a clean context, and the coordinator keeps only the reports. The same split is behind the [long-running agent pipeline](/long-running-agent-pipeline-lessons/) from an earlier post, where the orchestrator never opens the code.

## What it costs

- **Usage.** Every thread is a full session, so a project reaches the plan's limits sooner than a single session does.
- **Distance.** There is one more layer between us and the work, so we see less of how it was done. Opening a thread shows more, but we have to choose to look.
- **Conflicts.** Two threads can still change the same code and end in a merge conflict.
- **Reviews.** The bottleneck doesn't disappear, it moves. Somebody still has to review the pull requests and make the decisions. But that is the part of the job worth being needed for.

## So is the CLI dying?

That was my first thought, and the signs are easy to find. Boris Cherny, who created Claude Code, started 2026 [running five sessions in terminal tabs](https://howborisusesclaudecode.com/). In December he [told Lex Fridman](https://lexfridman.com/boris-cherny-katelyn-lesse-transcript/): "for my coding, probably 90% I do in Projects". And Projects [aren't available in the CLI](https://code.claude.com/docs/en/claude-projects) at all.

But "dying" is too strong. Claude Code still gets [several releases a week](https://code.claude.com/docs/en/changelog), and plenty of work belongs in a terminal:

- scripts and CI jobs, where one command goes in and one result comes out
- anything that needs a local database, an emulator or a VPN
- code that isn't on github.com, which cloud threads can't work with
- one hard task where we want to follow every step

Projects even use the CLI. When a task needs our own machine, running `claude remote-control` in a folder lets a thread work there.

So the CLI isn't going away. It is moving down a layer, from the place where we sit to one of the places where the work runs.

## Wrap-up

The terminal is still a great place to work with one agent. It was a poor place to manage five, and that was the job I had quietly given it.

Handing that job to a coordinator didn't make the agents smarter. It gave me one conversation instead of five, and a short list of what really needs me.

## Resources

- [Claude Code Projects documentation](https://code.claude.com/docs/en/claude-projects)
- [Projects redesigned: from folder to conversation](https://claude.com/resources/articles/projects-redesigned)
- [Long-running agent pipelines: five lessons from a real build](/long-running-agent-pipeline-lessons/)
- [Autonomous agents that sleep](/autonomous-agents-that-sleep/)
