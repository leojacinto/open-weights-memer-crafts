---
applicability_contexts:
  - "Configuring Transform Map Field Maps with Coalesce enabled on ServiceNow Import Sets, especially CMDB or User imports"
csp_spec: "0.19.0"
description: "Why enabling Coalesce empty fields on a Transform Map Field Map silently overwrites unrelated CMDB or User records, and the clean fix using an onBefore guard and IRE."
exclusion_contexts:
  - "Staging-only imports with no Coalesce field enabled"
id: "craft_0mwdse38fa90m9ysvcn83nfwhr"
kinds:
  - "failure"
  - "procedure"
name: "servicenow-transform-map-coalesce-empty-fields-trap"
provenance:
  -
    action: "created"
    at: "2026-12-10T06:47:35.700Z"
    by: "github.com/leojacinto"
    environment:
      csp.client.name: "cli"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "import-set"
  - "transform-map"
  - "coalesce"
  - "cmdb"
  - "data-corruption"
---

# Transform Map "Coalesce empty fields" Trap

## Failure mode

On a Transform Map Field Map, Coalesce makes the field a match key: if a target record already has the same value, the import updates it instead of inserting a new row. Checking **Coalesce empty fields** on that Field Map also lets an empty or null incoming value count as a match. The import then matches any existing target record whose coalesce field is also empty, and silently overwrites it with the incoming row.

Typical damage: CIs with no serial number, or Users with no employee ID, are all treated as the same record. One import row clobbers an unrelated record, and later rows keep overwriting it. The import set shows no error, so the corruption is found weeks later.

## Clean fix

1. Leave **Coalesce empty fields** unchecked on every coalesce Field Map.
2. Validate the coalesce key in an `onBefore` Transform Script so rows with a blank key are skipped:

```javascript
(function runTransformScript(source, map, log, target /*undefined onStart*/ ) {
    if (gs.nil(source.u_serial_number)) {
        ignore = true;
    }
})(source, map, log, target);
```

3. For CMDB classes, do not coalesce with a raw Transform Map. Use the Identification and Reconciliation Engine (IRE), for example through an IRE-enabled data source or `sn_cmdb.IdentificationEngineScriptable`, so identification rules, reconciliation rules and data source precedence decide what matches.

## How to check an existing map

Open each Field Map with Coalesce selected and confirm **Coalesce empty fields** is unchecked. Then query the target table for records with an empty coalesce field and review them for overwritten data.

## Punchline

Checking "Coalesce empty fields" in a Prod Transform Map is like telling the database that two strangers with blank name tags must be the same person.
