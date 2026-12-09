---
name: project-memory-reading
description: Read task-relevant project-memory documents with catalog-first evidence, integrity, freshness, and role-aware handoff rules.
---

# Project memory reading

## Applicability

Apply these rules to project-scoped work, regardless of launch directory. For tasks outside any project (e.g. user-wide assistant configuration or tool installation), read relevant files/docs directly; no PEM lookup, project bootstrap, or scout publication is required. Do not invent a project context. Project work launched elsewhere still follows the project-memory rules.

## Role separation

For project work, the **lead** primarily relies on relevant PEM plus user requirements, governing instructions, plans, and execution/verification reports. It may directly read known, exact source/config/doc locations and linked references for bounded questions that do not require discovering business-function rules. Such focused reads need no scout or PEM publication; they do not permit broad source/history/map discovery, direct PEM mutation, or bypassing missing/stale evidence for PEM-dependent claims. A **scout/source-writing explorer** researches material gaps and publishes verified PEM. A bounded author or verifier may inspect only exact assigned source, diffs, tests, and relevant docs; it must request a scout for broad or missing knowledge. Operational inputs are not alternative project-knowledge stores.

## Read workflow

1. Call `project_memory_catalog` first; never guess slugs. Select only task-relevant entries, then retrieve `project_memory_details`. Details include content, source captures/evidence, integrity, freshness, status, and newest-five history reasons. Use history only for older records and paginate its cursor.
2. Treat current source as factual authority, while recognizing PEM is not infallible. A catalog entry is `actual` or `archived`; archived details remain readable historical evidence but report freshness `not_applicable` because source files are not read. Freshness is not semantic completeness: a valid hash does not prove that the document covers the needed behavior. Keep facts, unknowns, inference, and historical claims explicit.
3. If knowledge needed for a business-function or other PEM-dependent claim is missing, stale, insufficient, or contradictory, route the gap through the lead to a scout. The scout researches and publishes verified PEM; the lead re-reads it before continuing. If PEM is unavailable, block dependent claims. Do not read source/history/maps directly as a fallback or fabricate PEM. This gate does not block allowed focused reads or non-project work.
4. If captured sources are changed, missing, or unreadable, the scout refreshes dependent prose and flow, not just hashes. Dirty files alone do not establish an intentional-staleness exception; only confirmed ongoing changes that make refresh temporarily pointless permit an explained deferral.
5. Do not directly edit PEM. The scout retrieves editable details immediately before exact edits. Preserve the six-tool boundary, evidence, and integrity warnings. Archived documents cannot be written or edited. Use archive to preserve historical content; supersede requires verified replacements, deletes the target, and may report controlled best-effort partial cleanup without cross-document rollback.

## Handoff

Pass only relevant documents, not the full graph or a default dump. Include project/worktree identity, full selected content and source evidence, truthful status/freshness/integrity, unknowns, and newest-five history reasons. A delegate must not rely on a bare slug or an unavailable macro; see the delegation and macro references.
