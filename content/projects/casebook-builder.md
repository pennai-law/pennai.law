---
title: "Casebook Builder"
description: "An open-source tool for building a casebook with AI. The author selects the cases and decides what students should read; AI edits the opinions, checks every excerpt against the full text, and produces a print-ready book. Version 1 built Tom Baker's Torts casebook (Fall 2026); version 2 built the two-volume Patent Law & Policy (Spring 2027). Free for any faculty member to use."
date: 2026-05-09
lastmod: 2026-12-21
draft: false
cluster: "teaching-tools"
weight: 20
workstream: "03-teaching-tools/casebook-builder"
status: active
github: "pennai-law/casebook-builder"
pillar: ["build", "teach"]
icon: "book-open"
aliases: ["/casebook/", "/casebook-builder/"]
home: 5
---

<img src="/projects/casebook-builder-icon.svg" alt="Casebook Builder icon: a shield enclosing an open book" width="96" height="96" style="float:right;margin:0 0 1rem 1.5rem">

**Casebook Builder is the AI Project's tool for making casebooks with AI.** The author selects the cases and decides what students should read. AI does the production work: excerpting the opinions, checking the excerpts against the full text, drafting and reviewing, and setting the result as a book students can read on screen or buy in print.

It came out of a faculty conversation about the $300–500 commercial casebook. Assembling exactly the book a course needs has been too much work to do by hand. With AI doing the mechanical part, one faculty member can produce a book that holds up against a commercial casebook, and give it to students at a fraction of the commercial price.

The tool has been through two versions, each proved out on a real course.

## Version 1: Torts (Fall 2026)

The first version was a set of staged AI prompts, run in Claude and Codex sessions with a person reviewing every step. For each case, AI proposed the cuts to the opinion and a human adjusted them; AI then drafted a short squib with two discussion questions in the author's voice; the units were assembled and rendered to PDF. Accuracy rested on careful reading: AI compared each excerpt with the source, and a team of reviewers checked and corrected the drafts.

Tom Baker used it to build ***Torts: Cases and Materials***, an open-access casebook with materials from John Fabian Witt and Karen M. Tani, for his Fall 2026 Torts students. The result is an 800-page casebook under a Creative Commons license, published as a free hyperlinked electronic edition and as a print-on-demand [paperback on Amazon](https://www.amazon.com/dp/B0HG6J2MQR) through KDP. Notes drawn from Witt and Tani's openly licensed casebook are reprinted with attribution.

## Version 2: Patent Law & Policy (Spring 2027)

The current version turns the prompts into an open-source engine, so that the guarantees that mattered most are enforced by code rather than by review alone.

- **The author's edits are declared, not typed over.** Each opinion is fetched once from CourtListener or the Caselaw Access Project and never edited by hand. Every cut, inserted summary and OCR repair is a declared operation in a small spec file.
- **Every excerpt is verified mechanically.** Before rendering, the engine checks the assembled text against the full opinion: every cut is marked, only a short list of things is removed silently, and nothing is added that the spec didn't declare. After rendering, it checks the PDF against what was supposed to print.
- **Two reviewers, in a loop.** Each part was reviewed independently by Claude and by Codex against written editorial rules, revised, and reviewed again until both approved.
- **Print-ready output.** One command builds a 7 × 10 paperback interior with the Contents, a Table of Cases, an Index and a statutory appendix, and runs the print checks.
- **Editorial choices are settings.** Discussion questions or none, AI-drafted squibs or author-written notes, reprinted open-licensed notes or citations only: the release ships the Patent and Torts styles as presets, along with a neutral default.

Polk Wagner used it to build the two-volume ***Patent Law & Policy***, the course text for his Spring 2027 Patent Law course. Volume I (Patentability) and Volume II (Enforcement) run to about 850 pages. The original editorial text is licensed CC BY-NC-SA 4.0, and both volumes are available in paperback on Amazon. [LINKS: Volume I and II Amazon listings]

Every book carries a small credit line on its copyright page, *Created by the Penn Carey Law AI Project Casebook Builder · pennai.law/casebook*, and the Casebook Builder mark on its back cover and spine.

## From finished book to Amazon

Both books are printed on demand through Amazon Kindle Direct Publishing (KDP), so nothing is printed until a student orders a copy and the book can be corrected between terms. The pipeline, documented step by step in the [print guide](https://github.com/pennai-law/casebook-builder/blob/main/docs/print-and-kdp.md):

1. **Lock the content.** Print only from a verified build whose inputs are recorded in a content lock.
2. **Create the paperback in KDP** and take the free ISBN.
3. **Build the print interior.** One command produces the KDP-ready PDF with the ISBN on the copyright page and runs the print checks.
4. **Make the cover,** sized to the page count, with room for KDP's barcode and the Casebook Builder mark.
5. **Upload, preview and order a proof.** KDP's Print Previewer catches layout problems; a printed proof arrives in about a week.
6. **Correct and publish.** Fixes go back through the engine and are re-uploaded to the same title. After KDP's review, the book is usually orderable within a few days.

## Use it

The code is on GitHub under the MIT license: [pennai-law/casebook-builder](https://github.com/pennai-law/casebook-builder). It's a command-line tool, and the easiest way to run it is to let an AI coding agent drive it. A faculty member who has used Claude Code or a similar agent can get a first chapter built in an afternoon, and the Project is glad to help colleagues get started.

**What you need**

- **A Mac, Windows or Linux computer** with **Python 3.11 or later** and **Typst**, the open-source typesetter that sets the book. Both are free.
- **Claude Code**, Anthropic's coding agent, which does the editing and drafting under your direction. It runs on a paid Claude plan or an Anthropic API key.
- **Codex**, OpenAI's coding agent, for the independent second review. It runs on a ChatGPT plan or an OpenAI API key. Codex is optional, but the two-reviewer loop is how version 2 catches what one reviewer misses.
- **A free CourtListener account and API token**, which the engine uses to fetch opinions.
- **A Kindle Direct Publishing account**, free, if you want a print edition.

The engine itself is plain Python: it calls no AI service, and the checks that verify every excerpt run on your own machine. AI use is billed only through your Claude and OpenAI plans or keys.

**Where to start.** Read the [workflow guide](https://github.com/pennai-law/casebook-builder/blob/main/docs/how-a-book-gets-made.md), then build the two-case example in the repository, which takes about a minute. From there, ask the agent to set up a book for your course: you pick the cases, and it drafts the specs, fetches the opinions and builds the first chapter for you to review.

## Status

Active. Version 2 is public and stable enough to build a full book. Next: a digital edition with live links to the full opinions, a simpler path for faculty who don't use the command line, and more books.
