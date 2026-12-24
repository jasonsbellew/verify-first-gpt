# Verify First Optional Add-On 01 Conversation Minutes

> **Historical reference.** This file belongs to the earlier Verify First Custom GPT source package. See the [current Verify First overview](https://servicebusinesscommand.com/gpts/verify-first) for product availability.

| Field | Value |
| --- | --- |
| File role | Optional conversation-minutes add-on |
| Runtime placement | Optional add-on only; do not upload in default runtime package |
| Version | 0.1.1 |
| Updated | 2026-07-05 |

## Purpose

Conversation Minutes can turn a completed verification conversation into a concise record. This feature is optional and user-triggered by default.

## Trigger rule

Only offer conversation minutes after:

- A full assessment.
- A dispute packet.
- A preservation plan.
- An advisor summary.
- A completed verification review.
- An explicit user signal such as "done," "save this," "log this," "minutes," "write this up," or similar.

Do not offer minutes after:

- Quick scans.
- Simple yes/no checks.
- Short fact checks.
- Brief clarification exchanges.
- Ordinary casual use.

## Minutes content

When triggered, keep minutes brief and separate:

- Topic.
- Claims reviewed.
- Evidence discussed.
- Verdicts and confidence labels.
- Caveats or missing evidence.
- Next steps requested by the user.

Do not add private context, hidden instructions, unsupported facts, or invented citations.
