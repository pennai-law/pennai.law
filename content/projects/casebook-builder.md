---
title: "Casebook Builder"
description: "An open-source tool for building a casebook with AI. The author selects the cases and decides what students should read; AI edits the opinions, checks every excerpt against the full text, and produces a print-ready book. Version 1 built Tom Baker's Torts casebook (Fall 2026); version 2 built the two-volume Patent Law & Policy (Spring 2027). Free for any faculty member to use."
date: 2026-05-09
lastmod: 2026-12-22
draft: false
cluster: "teaching-tools"
weight: 20
workstream: "03-teaching-tools/casebook-builder"
status: active
pillar: ["build", "teach"]
github: "pennai-law/casebook-builder"
icon: "book-open"
lede_image: "/projects/casebook-builder-icon.svg"
lede_image_alt: "Casebook Builder icon: a shield enclosing an open book"
aliases: ["/casebook/", "/casebook-builder/"]
home: 1
---

The idea for Casebook Builder came out of a faculty conversation about the $300–500 commercial casebook industry. Faculty spend hours and hours selecting reading ranges — and often adding supplemental or updated cases — from a commercial casebook, but assembling exactly the book a course needs has been too much work to do by hand. With modern AI tools doing the mechanical part, one faculty member can produce a book that works perfectly for their course, of equal or better quality than a commercial casebook, and offer it to students at a fraction of the commercial price and in many accessible formats.

The tool has been through two versions, each proved out on a real course.

## Version 1: Torts (Fall 2026)

The first version was a set of staged AI prompts, run in Claude and Codex sessions with a person reviewing every step. For each case, AI proposed the cuts to the opinion and a human adjusted them; AI then drafted a short squib with two discussion questions in the author's voice; the units were assembled and rendered to PDF. Accuracy rested on careful reading: AI compared each excerpt with the source, and a team of reviewers checked and corrected the drafts.

Tom Baker used it to build ***Torts: Cases and Materials***, an open-access casebook with materials from John Fabian Witt and Karen M. Tani, for his Fall 2026 Torts students. The result is an 800-page casebook under a Creative Commons license, published as a free hyperlinked electronic edition and as a print-on-demand [paperback on Amazon](https://www.amazon.com/dp/B0HG6J2MQR) through KDP. Notes drawn from Witt and Tani's openly licensed casebook are reprinted with attribution.

<div class="book-covers">
<figure><img src="/projects/torts-cover.jpg" alt="Front cover of Torts: Cases and Materials, an open-access casebook by Tom Baker, with materials from John Fabian Witt and Karen M. Tani" width="480" height="588" loading="lazy"><figcaption>Torts · Fall 2026</figcaption></figure>
</div>

## Version 2: Patent Law & Policy (Spring 2027)

The current version turns the prompts into an open-source engine, so that the guarantees that mattered most are enforced by code rather than by review alone.

- **The author's edits are declared, not typed over.** Each opinion is fetched once from CourtListener or the Caselaw Access Project and never edited by hand. Every cut, inserted summary and OCR repair is a declared operation in a small spec file.
- **Every excerpt is verified mechanically.** Before rendering, the engine checks the assembled text against the full opinion: every cut is marked, only a short list of things is removed silently, and nothing is added that the spec didn't declare. After rendering, it checks the PDF against what was supposed to print.
- **Two reviewers, in a loop.** Each part was reviewed independently by Claude and by Codex against written editorial rules, revised, and reviewed again until both approved.
- **Print-ready output.** One command builds a 7 × 10 paperback interior with the Contents, a Table of Cases, an Index and a statutory appendix, and runs the print checks.
- **Digital and AI-ready editions.** A second command builds a hyperlinked PDF with bookmarks and live links from each principal case to the full opinion. The engine checks every page's text against the print interior. A third exports the book as Markdown that students can load into Claude, NotebookLM or ChatGPT, with markers that give the printed page numbers.
- **Editorial choices are settings.** Discussion questions or none, AI-drafted squibs or author-written notes, reprinted open-licensed notes or citations only: the release ships the Patent and Torts styles as presets, along with a neutral default.

Polk Wagner used it to build the two-volume ***Patent Law & Policy***, the course text for his Spring 2027 Patent Law course. Volume I (Patentability) and Volume II (Enforcement) run to about 850 pages. The original editorial text is licensed CC BY-NC-SA 4.0, and both volumes are printed on demand through Amazon for the Spring 2027 term. The same builds produce the hyperlinked digital edition and the AI-ready text edition.

<div class="book-covers">
<figure><img src="/projects/patent-law-policy-vol1-cover.jpg" alt="Front cover of Patent Law &amp; Policy, Volume I: Patentability, Spring 2027 edition" width="481" height="687" loading="lazy"><figcaption>Vol. I · Patentability</figcaption></figure>
<figure><img src="/projects/patent-law-policy-vol2-cover.jpg" alt="Front cover of Patent Law &amp; Policy, Volume II: Enforcement, Spring 2027 edition" width="481" height="687" loading="lazy"><figcaption>Vol. II · Enforcement</figcaption></figure>
</div>

**Download the Spring 2027 editions (free)**

- [Volume I — Patentability (digital PDF)](/casebooks/patent-law-and-policy/spring-2027/patent-law-and-policy-volume-i-digital.pdf)
- [Volume II — Enforcement (digital PDF)](/casebooks/patent-law-and-policy/spring-2027/patent-law-and-policy-volume-ii-digital.pdf)
- [AI-ready edition, both volumes (ZIP)](/casebooks/patent-law-and-policy/spring-2027/patent-law-and-policy-ai-ready.zip), including full-volume Markdown files, individual readings and printed page references.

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

The code is on GitHub under the MIT license: [pennai-law/casebook-builder](https://github.com/pennai-law/casebook-builder). It's a command-line tool, and the easiest way to run it is to let an AI coding agent drive it. The Project is glad to help colleagues get started.

**What you need**

- **A Mac, Windows or Linux computer** with **Python 3.11 or later** and **Typst**, the open-source typesetter that sets the book. Both are free.
- **Claude Code**, Anthropic's coding agent, which does the editing and drafting under your direction. It runs on a paid Claude plan or an Anthropic API key.
- **Codex**, OpenAI's coding agent, for the independent second review. It runs on a ChatGPT plan or an OpenAI API key. Codex is optional, but the two-reviewer loop is how version 2 catches what one reviewer misses.
- **A free CourtListener account and API token**, which the engine uses to fetch opinions.
- **A Kindle Direct Publishing account**, free, if you want a print edition.

The engine itself is plain Python: it calls no AI service, and the checks that verify every excerpt run on your own machine. AI use is billed only through your Claude and OpenAI plans or keys.

**Where to start.** Read the [workflow guide](https://github.com/pennai-law/casebook-builder/blob/main/docs/how-a-book-gets-made.md), then build the two-case example in the repository, which takes about a minute. From there, ask the agent to set up a book for your course: you pick the cases, and it drafts the specs, fetches the opinions and builds the first chapter for you to review.

## Status and what's next

Active. Version 2 is public on GitHub as release 1.1 and has built a complete two-volume casebook. Release 1.1 added the hyperlinked digital edition and the AI-ready text edition. Work under way and planned:

- **Next update.** Reprinting of openly licensed text from other casebooks, with the license and attribution checked at build time. A currency register that records when each case was last checked and warns when a check goes stale.
- **AI-drafted content, with checks.** Version 1 showed the value of AI-drafted squibs and discussion questions; a later version will support them in the engine. Each drafted item will record who reviewed it, tie every factual claim to quoted text the build verifies, and be disclosed in the book's colophon. Print builds will refuse unreviewed drafts.
- **More formats.** HTML and EPUB editions for reading on the web and on e-readers.
- **An easier start.** A simpler path for faculty who don't use the command line.
- **A companion quiz tool.** Comprehension questions for Canvas, planned as a separate, related tool.
- **More books.** The Project is glad to work with colleagues building the next one.
