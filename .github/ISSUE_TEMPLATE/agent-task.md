---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The TripPay OpenAPI specs (see `downloadLatestOpenApiSpecs.bash`).
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Java (compiled with Java 21), Maven, Spring-friendly; published to Maven Central.

**Verify with:**
- Maven build and tests (`mvn clean verify`)

**Constraints for this repository:**
- Sources are generated from the TripPay OpenAPI specs. Fix problems in the upstream spec, then regenerate; do not hand-edit generated sources.
- Do not run release scripts, tag, publish or deploy. Releases are cut by a human.
- Keep public API compatibility: a breaking change must be called out in the issue.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
