---
title: "Linked Brief"
description: "Turns the briefs in an appeal and the record they cite into one linked PDF: each citation the tool can resolve opens its source at the cited page, and every cited page links back to the briefs that rely on it."
date: 2026-11-20
lastmod: 2026-12-18
draft: false
cluster: "practice"
weight: 70
status: active
pillar: ["build"]
icon: "link"
home: 2
---

Linked Brief takes the briefs in an appeal and the record they cite (the joint appendix, the cited cases, statutes, and patents) and builds a single PDF in which the citations work as links. Click a cite and the source opens at the cited page. Each cited page carries a "Cited at" strip that links back to every place in the briefs that relies on it, so a reader can work outward from the record as easily as inward from the brief.

## What it does

- **Links the citations it can resolve.** Record cites go to the stamped appendix page, case cites to the reporter's star page, and short forms and *Id.* cites to the source they refer to.
- **Builds return links.** The "Cited at" strip on each cited page points back to the brief pages that cite it.
- **Checks pin cites without AI.** Where a cite names a patent column or a transcript page, the tool compares it with the appendix page it points to and flags mismatches.
- **Runs an optional AI support check.** It flags record cites where the cited page may not support the sentence that cites it. A flag is a lead for a person to check, not a finding.
- **Reports what it could not do.** Unresolved cites, pages missing from the record, and links that open a source without a page-level match are listed rather than hidden.

## Why this matters

Judges, clerks, and lawyers spend a great deal of an appeal moving back and forth between a brief and the record. Working links cut that time, and checking each cite against the page it points to catches mistakes before a reader on the other side of the case does.

## Status

Proof of concept built on a real appeal; a pilot with a law firm is being set up. The code is not yet public.
