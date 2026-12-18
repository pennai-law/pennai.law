---
title: "AI Skills for Law Faculty"
description: "Installable skills that help an AI assistant draft exam questions, build class problems, check slides against readings, and prepare a class session."
date: 2026-12-18
weight: 150
toolkit_category: "teaching"
toolkit_group: "teaching"
audience: ["faculty"]
availability: "public"
version: "December 2026"
icon: "wrench"
---

A skill is a set of written instructions that an AI assistant loads when a request calls for it. The Project publishes nine skills for law teaching in an open repository, [law-faculty-skills](https://github.com/pennai-law/law-faculty-skills). Each one is a folder with a `SKILL.md` file in the open [agentskills format](https://github.com/agentskills/agentskills), so the same folder works in Claude Code, Gemini CLI, ChatGPT, and other tools that read the format.

Once a skill is installed, you ask in plain language. "Generate 20 multiple-choice questions on chapters 3–5" starts the MCQ generator; "prep class 8" starts class prep.

## Exams

- **law-mcq-generator** — Multiple-choice questions for any law course, written as fact-pattern clusters, with distractors checked against the doctrine and an answer key. The [MCQ Creator]({{< relref "/projects/mcq-creator" >}}) project builds on this skill.
- **law-essay-generator** — Essay exam questions, both issue spotters and fact patterns, each with a rubric and a model answer. The [Essay Creator]({{< relref "/projects/essay-creator" >}}) project builds on this skill.

Both start from your syllabus and assigned readings and check that every tested issue traces back to them.

## Class preparation

- **law-class-problems** — Creates or revises in-class problems and hypotheticals tied to a session's readings.
- **law-class-prep** — Prepares one session end to end: checks the slides against the readings, checks the class problems, and produces a lecture guide.
- **lecture-slide-reviewer** — Reviews lecture slides against the assigned readings for coverage, gaps, and pacing.
- **materials-md** — Converts PDF, Word, PowerPoint, or HTML course materials into clean markdown for an AI tool to read. It runs the Project's [materials-converter](https://github.com/pennai-law/materials-converter).

## Supporting skills

- **law-document** — Penn Carey Law formatting for Word output. The exam and class-prep skills use it for their .docx files.
- **tufte-visuals** — Guidance for honest, readable charts, tables, and diagrams. law-document draws on it.
- **docx-comment-summary** — Pulls every reviewer comment from one or more Word files into a single report.

## Installing a skill

In Claude Code, the simplest route is to ask Claude to do it:

```
Install the law-mcq-generator skill from
https://github.com/pennai-law/law-faculty-skills into ~/.claude/skills/
```

The repository's README has the steps for Gemini CLI and ChatGPT. It also covers the optional sub-agents that run extra quality checks for the exam and class-prep skills. Skills that produce Word files need Python and the `python-docx` package.

For the AI tools Penn faculty can use, and the data rules that apply to each, see the [AI Resources Portal](https://resources.pennai.law/).

## Using the output

The skills produce drafts. Read every question, rubric, and model answer before it reaches students. The built-in checks catch many structural flaws, but whether the law is stated correctly is still your call.

The exam generators ship with an Intellectual Property course preset. You can add your own course, with its casebook and doctrinal areas, to the preset table in the skill's `SKILL.md`.

The skills are licensed [CC BY 4.0](https://github.com/pennai-law/law-faculty-skills/blob/main/LICENSE): use and adapt them with attribution. Questions go to the [Project]({{< relref "/contact" >}}).
