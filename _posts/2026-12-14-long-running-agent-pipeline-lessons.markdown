---
title: "Long-running agent pipelines: five lessons from a real build"
image: /images/og/long-running-agent-pipeline-lessons.png
description: "Five lessons from a multi-agent pipeline that runs for hours: a facts file, a frozen contract, parallel subagents, a lean orchestrator and a read-only reviewer."
date: 2026-12-14T10:00:00+01:00
excerpt: "A single agent session handles minutes of work. Hours of work need an orchestrator, parallel subagents and a few agreements about what they share. Five lessons from one real multi-agent build: a 3D jet engine that starts as a grey box."
tags:
  - ai
  - system-design
published: true
---

A single agent session handles a task that takes minutes. Stretch the task to hours and the session degrades in three familiar ways: the context window fills up and early instructions fade, the work runs serially because one session does everything, and the model starts filling gaps with hallucinated facts.

The usual answer is a multi-agent pipeline, where one coordinator session, the orchestrator, hands narrow jobs to subagents that each start with a fresh context. Whether that works depends less on the prompts than on what the agents share. This post walks through one long-running pipeline of that kind, and the five lessons it taught us.

![The same 3D scene at four moments of one build: a grey box after 45 minutes, the first real engine after 1 hour 28 minutes, a fixed camera after 2 hours 9 minutes, and the finished engine, cut open with air streaming through it, after 5 hours.](/images/long-running-agent-pipeline/progress.webp){: width="1600" height="350"}

## The build: a jet engine explainer

[What makes it tick](https://whatmakesittick.github.io/) is a site of interactive 3D explainers, and one of them shows [how the biggest airliner engine makes its thrust](https://whatmakesittick.github.io/ge9x-turbofan/).

![The finished turbofan explainer: a 3D jet engine on a test stand with labelled parts, controls under it, live numbers in a panel, and the first chapter of text on the right.](/images/long-running-agent-pipeline/finished.webp){: width="1600" height="1000" loading="lazy"}

A 3D engine runs on a test stand while six chapters follow the air through it, from the fan at the front to the exhaust at the back. The camera moves with the text, and the whole page exists in eight languages.

That makes three kinds of work: a 3D model, the code that runs it, and a lot of text with real numbers in it. A pipeline of agents did all three in one day:

![The pipeline: a brief from a person, a facts sheet from a research agent, a spec with frozen files, then a modeller, a builder and a writer working at the same time, then a read-only review and a round of fixes. One coordinator session starts every agent.](/images/long-running-agent-pipeline/pipeline.svg){: width="904" height="430" loading="lazy"}

The pipeline itself is small: one markdown file with nine steps for the coordinator, and one prompt file per role. The engine went from a grey box to its finished look in about five hours, and every time mentioned below comes from the commit history of that build.

## Lesson 1: collect the facts first

Models state numbers with the same confidence whether or not they are right. In a long run a hallucinated number is expensive, because it gets copied into the code, the text and every translation before anyone looks.

So the first subagent in this pipeline is a researcher that has web search and is told not to touch the repository. Its only output is a facts sheet, where every fact has a source and a label: confirmed, approximate, disputed or unverified. Its prompt says that an unverified number is "never guessed", and the writer's prompt allows only numbers that come from that sheet.

For the engine, the main numbers then became the first file of code:

{% highlight typescript %}
export const FAN_BLADES = 16;
export const COMPRESSOR_STAGES = 11;
export const COMPRESSOR_RATIO = 27;
export const HPT_STAGES = 2;
export const LPT_STAGES = 6;
{% endhighlight %}

The 3D fan counts its blades from this file, and the text says "16 big blades" and "squeezes it 27 to 1" to match. No agent had to recall a number from its weights.

## Lesson 2: fix what the agents share

Parallel subagents are what make a long run shorter. They are also where it usually falls apart, because each one invents its own names and interfaces, and the merge at the end turns into a rewrite.

So before fanning out, a planning agent writes a spec and commits the code that every other agent will import: the ids of every part and phase, the engine's numbers, and the interface that the 3D model has to implement. For the engine that came to 27 files, tests included. From that commit on they are frozen: every prompt forbids editing them, and an agent that is blocked by one reports the change it needs instead of making it.

One of the frozen files is a placeholder implementation of that interface. It is only a few boxes, but every label anchor is already in its place, so the page runs end to end before the real model exists.

![The turbofan page 45 minutes into the build: the engine is a grey box and the person next to it is an orange box, but the labels, the timeline, the numbers panel and the chapter text are all there.](/images/long-running-agent-pipeline/placeholder.webp){: width="1600" height="1000" loading="lazy"}

This is the page 45 minutes into the build. The engine is a grey box and the person next to it is an orange one, but everything around them is real: the labels, the timeline, the live numbers and the text.

## Lesson 3: one owner per file

With the contract frozen, three subagents run at the same time:

- The **modeller** builds the real engine behind the frozen interface.
- The **builder** writes the page code against the placeholder.
- The **writer** writes six chapters in English and then the seven translations.

Each one gets its own git worktree and branch, and its prompt lists exactly the files it owns. No file has two writers, so joining the three branches is a rebase and a fast-forward.

Swapping in the real engine is just as small: the factory function points at the real implementation, and the placeholder is deleted. Nothing else has to change, because the ids and the interface were fixed from the start.

![The turbofan page after 1 hour 28 minutes: the grey box is replaced by a real 3D engine with the same labels, but the engine is small in the frame and the camera does not face the fan.](/images/long-running-agent-pipeline/first-engine.webp){: width="1600" height="1000" loading="lazy"}

This is the first real engine, 1 hour 28 minutes in. It works, but it is not good yet: the engine sits small in the frame, and the camera does not face the fan, which is what this chapter is about.

## Lesson 4: keep the coordinator small

The coordinator session lives for the whole run, which makes its context window the scarcest resource in the pipeline. Every file it opens and every log it sees stays there, and once the window fills up it starts losing track of the plan.

So the coordinator delegates the reading as well as the writing:

- It never opens the code or the architecture document. Subagents read those in their own context.
- Every subagent ends with a report of at most 30 lines: what changed, where it deviated from the spec, and what the coordinator has to decide.
- Work is handed over as file paths, never as pasted content.
- Screenshots are reviewed as one contact sheet per device, opened once.

![A contact sheet of the first engine: six screenshots in a grid, one for each chapter, from the fan to the reverser.](/images/long-running-agent-pipeline/contact-sheet.webp){: width="1800" height="798" loading="lazy"}

Here is the first engine in all six chapters, as a single image in the coordinator's context instead of six. Problems are easy to spot at this size, and three fixes followed within forty minutes: the fan became the centre of the first view, the camera turned to face it, and the labels stopped running off the screen on a phone.

## Lesson 5: the reviewer only reports

An agent that reviews and fixes in the same pass leaves no trace. Problems disappear silently, and nobody can tell what was wrong or whether the fix was right.

So the reviewer is a separate subagent with a read-only brief. It starts with a fresh context, checks every number against the facts sheet and the code against the spec, and writes its findings to a file, sorted by owner. A fixer agent takes the code findings, the writer is resumed for the text, and the coordinator handles anything that touches the frozen files.

For the engine, the review ran while the model was still a box, and it led to two code fixes and a revised text in all eight languages.

## What carries over

None of this is specific to jet engines. Read as hints for any long-running agent workflow, the five lessons are:

1. **Ground the run in a facts file.** Research first, and let later agents take facts only from that file.
2. **Freeze the shared contract before fanning out.** Names, interfaces and a placeholder implementation, committed and off limits.
3. **Give every file one owner.** One worktree, one branch and one list of owned files per subagent.
4. **Protect the orchestrator's context.** Short reports and file paths go in, and nothing else.
5. **Separate finding from fixing.** A read-only reviewer writes the findings, and other agents act on them.

What they have in common is that state moves out of context windows and into files, where any agent can read it and none can quietly drift away from it. That is what lets every subagent start cold, with a prompt and a few file paths, do one narrow job and exit. The run as a whole is long, but no single context is.

These lessons come from one pipeline, so they are a starting point and not a law.

## What it costs

- **Planning comes first.** The facts sheet and the spec are written before anything shows on screen, and a mistake in the spec is cheap only until the agents fan out.
- **Frozen files are hard to change.** Changing one in the middle of a run sends every subagent back through its tests.
- **The first result is not the final one.** The real engine appeared after an hour and a half, and it took until the five-hour mark to reach its finished look. The time in between went into detail: a gearbox, pipes, coloured shafts, streams of air, and text rewritten to match.

![The cutaway view of the engine twice: the first version after 1 hour 28 minutes with plain orange parts, and the finished version after 5 hours with coloured shafts, air streams, a gearbox and a starter.](/images/long-running-agent-pipeline/polish.webp){: width="1600" height="639" loading="lazy"}

## Wrap-up

A long-running workflow does not need a smarter model or a bigger context window. It needs narrow subagents and a few files that all of them share: the facts, the frozen contract and the ownership lists. Once those are in place the coordinator has very little left to do, which is exactly the goal.

## Resources

- [What makes it tick](https://whatmakesittick.github.io/)
- [The turbofan explainer](https://whatmakesittick.github.io/ge9x-turbofan/)
- [The pipeline's steps and prompts](https://github.com/whatmakesittick/whatmakesittick.github.io/tree/main/.claude/skills/new-explainer)
