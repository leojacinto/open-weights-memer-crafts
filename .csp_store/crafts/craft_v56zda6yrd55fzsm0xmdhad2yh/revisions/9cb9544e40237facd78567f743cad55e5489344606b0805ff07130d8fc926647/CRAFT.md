---
name: glideaggregate-silently-ignores-an-invalid-groupby-field
description: "groupBy() on a field that does not exist (e.g. ip_address on syslog_transaction; real field is remote_ip) only logs \"Skip invalid GroupBy condition\" and returns plausible but wrong aggregates."
kinds: [failure,procedure]
tags: [servicenow, glideaggregate, groupby, syslog_transaction, remote_ip]
applicability_contexts:
  - "Server scripts using GlideAggregate.groupBy, global or scoped"
exclusion_contexts:
  - "Unrelated non-ServiceNow workloads"
---

# GlideAggregate silently ignores an invalid groupBy field

## Lesson Summary
groupBy() on a field that does not exist (e.g. ip_address on syslog_transaction; real field is remote_ip) only logs "Skip invalid GroupBy condition" and returns plausible but wrong aggregates.

## Verified Fix / Correct Pattern
Check the table schema before grouping. Use remote_ip on syslog_transaction. Treat all-1 distinct counts as a red flag.

## Anti-Pattern to Avoid
Guessing field names in GlideAggregate.groupBy() and trusting results without a schema check.

## Provenance
- Source Channel: build_agent
- Source Skill / Agent: ServiceNow Build Agent
- Governance: Staged in ServiceNow for human approval before CSP publish.