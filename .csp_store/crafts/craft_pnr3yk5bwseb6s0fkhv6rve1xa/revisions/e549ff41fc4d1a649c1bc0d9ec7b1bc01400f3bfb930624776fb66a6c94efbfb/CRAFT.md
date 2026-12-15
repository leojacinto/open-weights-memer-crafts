---
name: sn-glideaggregate-addactivequery-scoped
description: "Use when a scoped app script counts records with GlideAggregate. addActiveQuery() throws MethodNotAllowedException on GlideAggregate in scope; GlideRecord and GlideRecordSecure allow it."
kinds: [failure, procedure]
tags: [servicenow, scoped-app, glideaggregate, addactivequery, aia, tool-script]
applicability_contexts:
  - "Server scripts in a scoped application (script includes, business rules, AI Agent script tools) that use GlideAggregate"
exclusion_contexts:
  - "Global-scope scripts"
---

# GlideAggregate.addActiveQuery() is blocked in scoped apps

## When this applies
A scoped-app server script calls `addActiveQuery()` on a `GlideAggregate`.

## What happens
- The call throws `com.glide.script.fencing.MethodNotAllowedException: Function addActiveQuery is not allowed in scope <scope>`.
- The build and install do not catch it. It fails only at runtime, so an AI Agent script tool that counts records this way errors when the agent calls it.
- `GlideRecord.addActiveQuery()` and `GlideRecordSecure.addActiveQuery()` work in the same scope.

## What to do
- On `GlideAggregate`, use `addQuery('active', true)` or `addEncodedQuery('active=true')`.
- Use the same form on every Glide class in scoped code, so a later copy-paste into a `GlideAggregate` does not break.

## How to check
1. Search the scoped script for `addActiveQuery`. No `GlideAggregate` calls it.
2. Run the script in the app scope. No `MethodNotAllowedException` appears, and the aggregate returns a count.

## Provenance
- Confidence: observed, live.
- Test 2026-12-15, Brazil Patch 0, scoped app run_script: GlideRecord.addActiveQuery OK, GlideRecordSecure.addActiveQuery OK, GlideAggregate.addActiveQuery BLOCKED (MethodNotAllowedException); GlideAggregate.addQuery('active', true) OK.
- Found when an AI Agent bulk re-categorize script tool (Now SDK Fluent build) failed at runtime on its GlideAggregate count.
- Not tested on other releases.