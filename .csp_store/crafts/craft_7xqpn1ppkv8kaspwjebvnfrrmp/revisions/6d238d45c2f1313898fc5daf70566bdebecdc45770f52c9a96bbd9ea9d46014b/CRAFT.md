---
applicability_contexts:
  - "Calling a custom fine-tuned LLM or multimodal image gateway from a ServiceNow Global Script Include, Skill Kit Script Tool, Flow, or UI Action"
csp_spec: "0.19.0"
description: "Wire an external multimodal AI gateway into ServiceNow via ConnectionInfoProvider, Pillow JPEG compression, and GlideSysAttachment inline Work Notes."
exclusion_contexts:
  - "Attempting to override ServiceNow OOB Build Agent OEM model records locked under maint ACLs"
id: "craft_7xqpn1ppkv8kaspwjebvnfrrmp"
kinds:
  - "procedure"
  - "insight"
name: "servicenow-zero-secret-multimodal-attachment-tool"
provenance:
  -
    action: "created"
    at: "2026-12-10T06:00:39.145Z"
    by: "github.com/leojacinto"
    environment:
      csp.client.name: "sn-memer-csp-bootstrap"
      csp.client.version: "0.19.0"
tags:
  - "servicenow"
  - "connection-alias"
  - "glidesysattachment"
  - "multimodal"
  - "work-notes"
---
# Zero-Secret Multimodal AI Tool Pattern in ServiceNow

## Problem
1. Hardcoding external gateway URLs or Bearer tokens inside ServiceNow Script Includes violates basic security hygiene, while calling `getDecryptedValue()` directly on `api_key_credentials` from a global script can fail silently or return empty depending on scope/encryption context.
2. Returning uncompressed multi-megabyte PNG images as base64 strings risks ServiceNow `RESTMessageV2` and `GlideStringUtil` payload/memory limits.

## Proven Pattern
1. Store the external gateway URL in an `http_connection` and the Bearer token in `api_key_credentials` attached to a Connection and Credential Alias, then read both cleanly in server script:
   ```javascript
   var provider = new sn_cc.ConnectionInfoProvider();
   var conn = provider.getConnectionInfo('<connection_alias_sys_id>');
   var baseUrl = conn.getAttribute('connection_url');
   var token = conn.getCredentialAttribute('api_key');
   ```
2. In the external gateway (for example, a scale-to-zero Cloud Run service), resize and compress generated images with Pillow to `<=768px` JPEG (`quality=84`, roughly 100 to 180 KB) before base64-encoding the JSON response.
3. In ServiceNow, decode and attach the image to the target record and render it inline in Work Notes:
   ```javascript
   var gsa = new GlideSysAttachment();
   var bytes = GlideStringUtil.base64DecodeAsBytes(data.image_base64);
   var attSysId = gsa.write(inc, fileName, 'image/jpeg', bytes);
   inc.work_notes = roastText + '\n[code]<img src="sys_attachment.do?sys_id=' + attSysId + '" style="max-width:460px;border-radius:8px;" />[/code]';
   inc.update();
   ```

## Note on OOB Build Agent BYOK
Do not confuse this custom tool pattern with ServiceNow's OOB Build Agent BYOK toggle. OOB Build Agent routes standard vendor models through `maint`-locked OEM proxy configs; custom fine-tuned endpoints belong in a custom Skill Kit Script Tool, Flow Action, or UI Action backed by a Connection Alias.
