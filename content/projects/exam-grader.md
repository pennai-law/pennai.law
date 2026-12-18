---
title: "Exam Grader"
description: "AI grading for law-school essay exams that learns from the professor's own grading. First run alongside faculty grading on the Spring 2026 Intellectual Property final."
date: 2026-05-09
lastmod: 2026-12-18
draft: false
cluster: "assessment-tools"
weight: 10
workstream: "02-assessment-tools/exam-grader"
status: active
github: "pennai-law/essay-grader"
pillar: ["build", "research"]
icon: "clipboard-check"
---

Exam Grader is the Project's tool for grading law-school essay exams. It doesn't grade against a model answer: students can take different defensible positions, and the tool scores the quality of the reasoning. It learns the standard from essays the faculty member has already graded, then scores the rest against a fixed rubric and explains each score.

The first real run was one essay question on the Spring 2026 Intellectual Property final at Penn Carey Law. Polk Wagner graded every answer himself. The tool scored the same answers alongside him for comparison, and its scores did not count toward grades. Every student was offered written feedback, drafted with AI from his scores and reviewed by him.

## What we're doing

- Learn each faculty member's standard from essays they have already graded, rather than from a generic rubric.
- Show the reasoning for each essay: the rubric points credited and why.
- Flag the answers where the tool is unsure, so a person looks at them.
- Compare the tool's scores with the faculty grader's and feed the differences back into the design.
- Build v2: two independent AI graders, a check of the rubric before any student answer is seen, and a suggested score only where the graders agree. Everything else goes to the professor, and the AI never finalizes a grade.

## Why this matters

Law-school exam grading is the highest-friction step in the teaching cycle and the place where consistency matters most. A grader that anchors to a faculty member's own calibration set — rather than to a generic rubric — is the version most likely to actually fit how that faculty grades. If it works, it changes how faculty allocate time at the most labor-intensive moment of the semester.

## Status

Active. Shares the underlying pipeline with the Exam Taker project. First run alongside faculty grading on the Spring 2026 IP final; v2 is in development. The next step is writing up the v1 results.
