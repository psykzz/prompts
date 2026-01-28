---
agent: agent
description: Perform a technical audit of repository changes over the last 3 months.
model: GPT-5.2
tools: ['execute/runTests', 'read', 'search', 'agent']
---
@workspace 

Role: Act as a Staff Engineer performing a technical audit. 

Task: Analyze the changes in this repository over the last 3 months.

Objectives:

Architectural Evolution: Identify any new patterns, services, or significant refactors. Did we move from REST to GraphQL? Did we introduce a new state management library?

Core Logic Diffs: Summarize major changes in the /src (or equivalent) directory. Focus on business logic shifts rather than boilerplate.

Dependency Shifts: Highlight major upgrades or new foundational libraries added to package.json or requirements.txt.

Infrastructure & DX: Note changes to CI/CD pipelines, Dockerfiles, or developer tooling.

Risk Assessment: Identify "hotspots" where the most churn has occurred.

Do not review vendor, third-party libraries, or auto-generated code.

Output Format: Provide a structured report with Markdown headers, a "TL;DR" for the biggest change, and a "Files to Review" list for high-impact diffs.
