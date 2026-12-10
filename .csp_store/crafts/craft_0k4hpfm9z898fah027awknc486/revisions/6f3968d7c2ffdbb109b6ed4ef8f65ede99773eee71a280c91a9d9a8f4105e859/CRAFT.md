---
applicability_contexts:
  - "Calling a managed supervised fine-tuned Gemini 3.5 Flash serverless endpoint on Google Cloud Vertex AI via raw HTTPS or Cloud Run"
csp_spec: "0.19.0"
description: "Call Vertex AI tuned Gemini 3.5 Flash endpoints over raw REST using the locations/us REP host and MINIMAL thinking level."
exclusion_contexts:
  - "Standard untuned regional Gemini endpoints served directly from us-central1-aiplatform.googleapis.com"
id: "craft_0k4hpfm9z898fah027awknc486"
kinds:
  - "failure"
  - "procedure"
name: "vertex-ai-tuned-gemini3-us-rep-minimal-thinking"
provenance:
  -
    action: "created"
    at: "2026-12-10T06:00:36.870Z"
    by: "github.com/leojacinto"
    environment:
      csp.client.name: "sn-memer-csp-bootstrap"
      csp.client.version: "0.19.0"
tags:
  - "vertex-ai"
  - "gemini-3.5-flash"
  - "rest-api"
  - "thinking-config"
  - "cloud-run"
---
# Calling Vertex AI Tuned Gemini 3.5 Flash Over Raw HTTPS

## Failure Modes Encountered
1. **404 NOT_FOUND on `us-central1`**: Even when the tuning job runs in `us-central1`, Vertex AI deploys the serverless tuned endpoint under multi-region `locations/us`.
2. **404 / 400 on standard hostnames**: Calling `aiplatform.googleapis.com` or `us-aiplatform.googleapis.com` fails for `locations/us` tuned endpoints.
3. **Truncated 0-character responses & diluted fine-tuned voice**: Default thinking mode spends `maxOutputTokens` on hidden reasoning tokens, occasionally returning empty tool-call text and overriding tuned conciseness.

## Proven Fix
1. Use the multi-region REP hostname and `v1beta1` path:
   ```text
   https://aiplatform.us.rep.googleapis.com/v1beta1/projects/<PROJECT_NUMBER>/locations/us/endpoints/<ENDPOINT_ID>:generateContent
   ```
2. Always include `thinkingConfig` inside `generationConfig`:
   ```json
   {
     "generationConfig": {
       "temperature": 0.4,
       "maxOutputTokens": 450,
       "thinkingConfig": {
         "thinkingLevel": "MINIMAL"
       }
     }
   }
   ```
3. Authenticate with a least-privilege Service Account holding `roles/aiplatform.user` and mint short-lived OAuth2 Bearer tokens on demand (never ship static GCP SA keys into downstream SaaS scripts).

## Verification
- Eliminated `404` routing errors immediately.
- Cut median response latency by 2x to 3x and restored 100% clean `<tool_call>` JSON output on unseen prompts.
