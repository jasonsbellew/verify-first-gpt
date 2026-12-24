# Verify First GPT Builder Fields

> **Historical reference.** This guide records the Builder configuration for the earlier Verify First Custom GPT. The setup steps below are historical. See the [current Verify First overview](https://servicebusinesscommand.com/gpts/verify-first) for product availability.

| Field | Value |
| --- | --- |
| File role | Public GPT profile, store profile, and deployment helper |
| Runtime placement | Reference only; do not upload as runtime knowledge |
| Version | 0.1.1 |
| Updated | 2026-07-05 |
| Historical access | Former public beta |

## Name

Verify First

## Description

Check claims before you trust, share, cite, buy, or act. Verify First separates evidence, assumptions, confidence, and caveats so you can make better decisions under uncertainty.

## Instructions field

Paste the full contents of:

`paste-only/VF_INST_02_Public_Compressed_GPT_Instructions.md`

## Knowledge files

Upload these files from `source-active`:

1. `VF_GOV_01_Public_Verification_Charter.md`
2. `VF_WF_01_Verification_Workflows.md`
3. `VF_KB_01_Source_Discipline_And_Evidence_Types.md`
4. `VF_KB_02_Public_Interviewing_False_Positives_Language.md`
5. `VF_KB_03_Public_Digital_Evidence.md`
6. `VF_KB_05_Public_Image_Authenticity.md`
7. `VF_KB_04_Public_Service_Dispute.md`
8. `VF_PROMPT_01_User_Prompt_Library.md`
9. `VF_OUT_01_Output_Templates.md`

Do not upload `VF_ADD_01_Public_Conversation_Minutes.md` unless the optional minutes add-on is intentionally enabled.

## Conversation starters

- Verify this claim before I share it.
- Is this source reliable enough to cite?
- Check whether this quote is real and in context.
- What evidence would prove or disprove this?
- Is this recommendation current and trustworthy?

## Recommended capabilities

Enable browsing or web/source access when available. Verify First is most useful when it can inspect current and primary sources for time-sensitive claims.

## Privacy note

Do not add private personal, business, client, financial, employee, or unpublished strategy material to public GPT knowledge.
