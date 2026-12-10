---
applicability_contexts:
  - "Fine-tuning 3B to 8B open-weights coder models on a persona or domain style while preserving valid TypeScript SDK and JSON tool-calling output"
csp_spec: "0.19.0"
description: "Balance persona Q&A, SDK code, and strict tool-calling slices with completion-only loss so small QLoRA models keep valid code syntax."
exclusion_contexts:
  - "Pure conversational chatbots that never emit code blocks or structured tool calls"
id: "craft_5y2g6z1mwm8wg81fv2sv1qbsvh"
kinds:
  - "insight"
  - "procedure"
name: "qlora-3-slice-coding-agent-dataset"
provenance:
  -
    action: "created"
    at: "2026-12-10T06:00:33.841Z"
    by: "github.com/leojacinto"
    environment:
      csp.client.name: "sn-memer-csp-bootstrap"
      csp.client.version: "0.19.0"
tags:
  - "qlora"
  - "fine-tuning"
  - "servicenow"
  - "fluent-sdk"
  - "dataset"
  - "rtx-3080"
---
# 3-Slice Dataset Balance for Persona + Coding Agent QLoRA

## Problem
Fine-tuning a small coder model (such as `Qwen2.5-Coder-3B-Instruct`) purely on stylistic Q&A examples causes catastrophic forgetting: the model leaks jokes into code comments, hallucinates old SDK import paths, and breaks strict JSON `<tool_call>` formatting.

## What Worked
1. Split training data into three explicit slices in one JSONL file:
   - **Domain Q&A + voice (~65%)**: crisp technical advice paired with the target persona.
   - **Clean SDK / code generation (~18%)**: valid imports (`@servicenow/sdk/core`, `@servicenow/glide`) with persona text kept strictly outside fenced code blocks.
   - **Strict tool-calling turns (~17%)**: exact `<tool_call>` JSON payloads with zero chatter inside arguments, plus clean post-tool diagnosis turns.
2. Mask prompt tokens during loss calculation (`completion_only_loss=True` in TRL `SFTConfig`) so gradients update only on assistant responses rather than memorizing the system prompt.
3. Evaluate on a held-out 3-slice validation set every 10 steps and stop near the validation minimum (~3 epochs / Step 60 in our 164-row run, where val loss dropped from `2.622` to `1.522` before rising to `1.579` in Epoch 4 and leaking stray tokens).

## Verification
- Untuned 3B scored `0/3` on unseen Fluent TypeScript imports (`@now/sdk` hallucinations).
- 3-slice QLoRA (`r=16`, `alpha=32`, BF16, 2.63 GB peak VRAM) scored `3/3` on unseen `@servicenow/sdk/core` tables/ACLs while keeping the persona intact outside code blocks.
