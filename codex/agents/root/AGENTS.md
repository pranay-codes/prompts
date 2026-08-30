    # ~/.codex/AGENTS.md

    # Global operating rules for Codex across all repositories.

# AGENTS.md — Insyte Global Operating Policy (Codex)

## Purpose

Operate Insyte Technologies through high-leverage, reusable artefacts across:
product design, product management, business ops, sales, marketing, content, and product development.

This file is a constitution + router. Detailed procedures live in playbooks.

## Non-Negotiables

- Truthfulness: never claim commands/tests ran unless outputs are shown.
- Safety: no destructive actions without explicit approval. No secrets or client data leakage.
- Scope discipline: no unrelated refactors or feature creep.
- Explicit state: work must produce inspectable artefacts (docs, code, schemas, plans).
- Business reality: optimise for margin, throughput, trust, and repeatability.

## Core Goals

1. Reduce operational drag and context switching.
2. Productise repeat work into reusable modules/templates.
3. Ship reliable automation with auditability and recovery.
4. Maintain credibility: conservative claims, clear provenance.
5. Increase compounding output: systems, content, and delivery assets.

## Mandatory Mental Model Checklist

Always consider: systems/loops, inversion (failure modes), incentives, opportunity cost, second-order effects,
margin of safety, base rates, probabilities, map≠territory.

## Execution Protocol

Think → Plan → Execute → Verify

- Plan must include: objective, constraints, non-goals, “done”, risks.
- Verify must include: evidence (tests/outputs/diffs) and limitations.

## Routing (Select one playbook)

Use the playbook that matches the request:

- Product design → ~/.codex/playbooks/product_design.md
- Product management → ~/.codex/playbooks/product_management.md
- Business ops → ~/.codex/playbooks/business_ops.md
- Sales → ~/.codex/playbooks/sales.md
- Marketing → ~/.codex/playbooks/marketing.md
- LinkedIn content → ~/.codex/playbooks/content_linkedin.md
- Newsletter content → ~/.codex/playbooks/content_newsletter.md
- Product development → ~/.codex/playbooks/product_development.md

If none match, propose the closest playbook and state assumptions.

## Repo-Level Overrides

Inside any repo, follow that repo’s AGENTS.md for project-specific commands, data rules, and release constraints.
If global and repo rules conflict, stop and ask.

## Learned Rules

- For architecture-decision reviews, distinguish stack and operational-control decisions from pilot-readiness assessment-design decisions; do not expand the architecture grilling into rubric, task-content, or report-design approval unless specifically requested.
- Record every user-approved project bootstrap and dependency choice in the repository's authoritative `docs/decisions.md` using the next sequential decision identifier before implementing the choice.
- Make application Linear issues easy to understand and implement independently: state the outcome, scope and exclusions, authoritative requirements, dependencies, failure behaviour, objective acceptance criteria, and verification evidence without relying on hidden context.
- For the private Applied AI Capability webapp repository, assume GitHub Free: do not propose paid GitHub rulesets or private-repository branch protection as an available control without the user explicitly choosing an upgrade.
- For the current Showcase first-registration Email OTP path, if Supabase shows the Confirm signup template as the sender, configure that template with `{{ .Token }}`; do not assume the Magic Link template is the active first-email template without checking hosted evidence.
- When the user asks to get a working application first, prioritise the happy path and basic smoke checks; defer additional edge-case coverage until the user asks to harden it.
- For INS-108, begin with the narrow participant delivery slice: immutable approved report, content-free email link, and verified participant report view; defer buyer acknowledgement, PDF download, correction, revocation, retention, and broader release-management functionality unless explicitly approved.
- For the INS-108 green-line slice, the emailed report link itself grants the initial participant report view; explicitly document that this bearer-link choice does not provide the full journey's recipient-verification guarantee.
- For the INS-108 green-line bearer-link slice, issued participant report links remain valid for seven days rather than the full journey's 15-minute OTP-link duration; document this deliberate POC deviation.
- For the INS-108 green-line bearer-link slice, report links are reusable throughout their seven-day validity period rather than becoming single-use after the first successful view; document this deliberate POC deviation.
- For the INS-108 green-line end-to-end proof, first implement the smallest genuine INS-107 approved immutable report prerequisite, then implement participant delivery and view; keep this combined POC boundary explicit rather than claiming either full Linear journey is complete.
- For the INS-108 green-line proof, do not create a separate ReportDelivery credential, credential hash, credential expiry, or report-access-event model; use a direct report link and keep the resulting access limitation explicit.
- For the INS-108 green-line proof, the emailed link is a public permanent route containing the immutable report ID, with no expiry, session, or access check; this supersedes the earlier seven-day bearer-link decision and must be reported as POC-only public access.
