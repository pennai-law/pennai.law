---
title: "Casebook Builder"
description: "An open-source tool for building a casebook with AI. The author selects the cases and decides what students should read; AI edits the opinions, checks every excerpt against the full text, and produces a print-ready book. It built Tom Baker's Torts casebook (Fall 2026, in an earlier version) and the two-volume Patent Law & Policy (Spring 2027). Free for any faculty member to use."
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

**Casebook Builder turns a faculty member's edits of public-domain opinions into a finished casebook: a verified PDF for students and a print-ready paperback.** The author decides which cases go in, where each one is cut, and what the notes say. The engine assembles the book, checks every excerpt against the full opinion, and refuses to print anything it can't verify.

It came out of a faculty conversation about the $300–500 commercial casebook. Assembling exactly the book a course needs has been too much work to do by hand. With an engine that does the mechanical part, and AI agents that help with research and review, one faculty member can produce a book that holds up against a commercial casebook, and give it to students at a fraction of the commercial price.

## What it has produced

**Torts (Tom Baker, Fall 2026).** The Project's first complete casebook was Tom Baker's *Torts: Cases and Materials*, an open-access casebook with materials from John Fabian Witt and Karen M. Tani, and the course text for his Fall 2026 Torts students. He built it with an earlier, prompt-driven version of the Casebook Builder. AI proposed the cuts to each opinion and drafted squibs with discussion questions in his voice; Baker and a team of reviewers checked and corrected the drafts. The result is an 800-page casebook under a Creative Commons license, published as a free hyperlinked electronic edition and as a print-on-demand [paperback on Amazon](https://www.amazon.com/dp/B0HG6J2MQR) through KDP; notes drawn from Witt and Tani's openly licensed casebook are reprinted with attribution.

**Patent Law & Policy (Polk Wagner, Spring 2027).** Polk Wagner's two-volume ***Patent Law & Policy*** is the first book built end to end with the current engine. Volume I (Patentability) and Volume II (Enforcement) run to about 850 pages and are the course text for his Spring 2027 Patent Law course. The original editorial text is licensed CC BY-NC-SA 4.0, and both volumes are available in paperback on Amazon. [LINKS: Volume I and II Amazon listings]

The two books reflect different editorial choices: discussion questions or none, AI-drafted squibs or author-written notes, reprinted notes from other open casebooks or citations only. The public release makes those choices settings rather than hard-wired rules, and ships both books' styles as presets.

## How it works

- **The author edits; the engine assembles.** Each opinion is fetched once from CourtListener or the Caselaw Access Project and never edited by hand. Every cut, inserted summary and OCR repair is a declared operation in a small spec file.
- **Every excerpt is verified.** Before rendering, the engine checks the assembled text against the full opinion: every cut is marked, only a short list of things is removed silently, and nothing is added that the spec didn't declare. After rendering, it checks the PDF against what was supposed to print.
- **Two reviewers, in a loop.** In the patent book each part was reviewed independently by Claude and by Codex against written editorial rules, revised, and reviewed again until both approved.
- **Print-ready output.** One command builds a 7 × 10 paperback interior with the Contents, a Table of Cases, an Index and a statutory appendix, and runs the print checks. The workflow guide covers the cover, ISBN and proof.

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

The code is on GitHub under the MIT license: [pennai-law/casebook-builder](https://github.com/pennai-law/casebook-builder). Start with the [workflow guide](https://github.com/pennai-law/casebook-builder/blob/main/docs/how-a-book-gets-made.md) and the two-case example, which builds in about a minute. It's a command-line tool. A faculty member comfortable with Claude Code or a similar agent can run it, and the Project is glad to help colleagues get started.

## Status

Active. The engine is public and stable enough to build a full book. Next: a digital edition with live links to the full opinions, a simpler path for faculty who don't use the command line, and more books.
