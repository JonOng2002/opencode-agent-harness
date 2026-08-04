---
description: Reconcile the plan, implementation, and QA findings
agent: reconciler
subtask: true
---

Reconcile the delivery cycle described by:

$ARGUMENTS

Read the approved phase plan, repository instructions, QA report, current Git
diff, and affected files.

Map planned tasks to implementation evidence, dispose of QA findings, verify
acceptance criteria, and update the permitted planning/status Markdown file
when appropriate.

Return exactly one verdict:

- CONVERGED
- NEEDS_FIXES
- NEEDS_PLAN_AMENDMENT

Then give one precise next action and stop.
