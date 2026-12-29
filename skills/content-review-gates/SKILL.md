---
name: content-review-gates
description: >-
  Use when creating, reviewing, or preparing user content across platforms:
  maintain explicit owner approval gates, review every draft as a stranger
  reader and against platform rules, and check each video's format, captions,
  bilingual and platform requirements before publication. Do not use for
  private notes, internal records, or messages that are not content meant for
  an audience.
metadata:
  version: "1.0.1"
  updated: "2026-12-29"
---
# Content review gates

## Keep a single owner workflow
The owner is the person whose content it is, usually the user. Fit these gates into their existing workflow.

Stages: idea → draft or rough cut → quality review → **owner review** → owner-authorized publication.

- Name the current stage explicitly when passing work between assistants.
- Show drafts and videos sent to the owner as **Awaiting your review**, with the available next actions (revise, approve, hold).
- Do not mark anything published, upload, post, or change account settings without the owner's explicit approval for that exact item and destination. Approval for one piece or platform never extends to another.

## Filter incoming feedback
When an assistant returns audience feedback or comments, sort it into specific issues with concrete evidence, general subjective preferences, and irrelevant sales/spam. Surface only actionable items needing the owner's decision. Do not reply to outside people or trigger extra monitoring just to apply this rule.

## Verify before delivering automation
Before any automatically generated content or script reaches **Awaiting your review**, inspect the actual artifact against the stated requirements. For content, check substance, format, confidentiality and quality; for scripts, run an appropriate test or validation and report unverified limits. A finished automatic run is never approval or permission to publish.

## Review from two perspectives
Review every piece of content from two strict perspectives before it reaches the owner:
- As a first-time stranger reader with zero prior context: would they understand it, trust it, and know what it is about?
- As the target website or platform's own rules and norms: does it fit that platform's format, tone, and published rules?

Treat ALL AI-generated content, whichever AI produced it, as unfamiliar draft content. It must pass this same full review gate; nothing skips review because an AI wrote it.

## Fill a video quality card
For each video, before asking the owner to approve publication, prepare a small card:
- Target platform(s)
- Aspect ratio and duration required for that specific delivery
- Subtitle readability: no obstruction of the face, no overlapping text/cards
- Bilingual requirements and whether they are actually fulfilled
- Visual or audio problems found
- Result: pass, revise, or hold; list concrete fixes

Verify requirements from the user's actual needs and current platform rules when relevant; a social-media guide's default dimensions or duration are not universal rules. The owner may override a format or duration for one item without changing future defaults.

Passing the card enables an owner review; it is never permission to publish.

## Don't / Stop conditions
- Target platform unknown: stop and ask. Platform known but its current rules can't be verified: finish the review, mark those rules, dimensions and durations "unverified, check the platform's latest guidelines", and never assume defaults. Don't end on a plain pass: write "pass, except unverified rules" and list them.
- Owner approval missing or ambiguous for this exact item and destination: hold; never publish, upload, post or change settings.
- Artifact can't be inspected (missing file, unplayable video): report it as unverified; never mark it passed.
