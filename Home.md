Welcome to the etl_ai_assisted wiki!

# Description

Build a Claude skill that triages incident logs end-to-end. You start with a UI-only log archive and a set of pre-built ETL scripts. You'll add an HTTP endpoint to expose the archive to Claude, author a markdown report template, run the pipeline manually (curl, parse, filter, categorize, aggregate, render), and finally wrap the whole flow as a single command: /triage-logs <log-id>. Run it on a fresh log and watch the same skill produce a same-shape report with no re-prompting.
What you'll learn:
* How to spot the gap between a UI-only tool and an automatable one
* How to compose a multi-stage pipeline from existing scripts
* How to package a workflow as a reusable, parameterized skill
* That a skill is an orchestrator over deterministic scripts and accessible tools (this seeds MCPs in Session 2)