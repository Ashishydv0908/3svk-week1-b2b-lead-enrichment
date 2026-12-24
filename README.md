# 3SVK Ecosystem Platform — Week 1: B2B Lead Enrichment & Verification Funnel

**Task ID:** `TSK-DCF9295F` | **File:** `workflow.gs` | **Due:** 2026-12-26

## Live Demo Sheet
- [Test Google Sheet (Viewer Access)](https://docs.google.com/spreadsheets/d/1vyANa2scVrYTX-6s7CdpW-JieU5OnnTVl4HW-qakza0/edit?usp=sharing)

## Architecture & Tabs
Running `runTestPipeline()` in Google Apps Script automatically creates and populates:
1. **`Raw_Sample_Leads`** — 15 synthetic B2B rows (including dirty/edge-case test records).
2. **`Leads_Master`** — Reference table for cross-run deduplication by normalized email or `domain::company` key.
3. **`Clean_Leads`** — Valid, unique rows with normalized casing, extracted root domains, deterministic 0–100 fit score, and non-sales tier (`Workshop_Sponsor`, `Workflow_Audit`, `Partner_Referral`, `General_Nurture`).
4. **`Review_Needed`** — Flagged incomplete, invalid, or duplicate records with explicit reasons.
5. **`Run_Logs`** — Audit trail of run IDs, UTC timestamps, counts, status, and execution duration.

## Resilience & Compliance
- **Concurrency:** Uses `LockService.getDocumentLock()`.
- **Secrets:** Reads optional API URLs/keys from `PropertiesService.getScriptProperties()`.
- **Quota & Retry:** Enforces `MAX_DAILY_RUNS = 20` and exponential backoff (`1s → 2s → 4s`) on HTTP 429/5xx.
- **PII-Free Verification Mapping:** `mapToVerificationFunnelEvent_()` hashes domains with SHA-256 and stays decoupled from public `certificates.json`.

## Outreach & Pitch Brief Template (Non-Sales)
| # | Target Tier | Segment Focus | Value-Proposition Angle | Suggested Artifact / CTA |
|---|---|---|---|---|
| 1 | `Workflow_Audit` | MSME / B2B SaaS (15–75 staff) | Replace manual spreadsheet triage with a locked, quota-safe Apps Script pipeline. | 15-minute read-only workflow hygiene audit checklist. |
| 2 | `Workshop_Sponsor` | Training & Dev-Tool Brands | Co-host a hands-on "B2B Automation & AI Workflows" lab with verified badges. | 1-page workshop syllabus and anonymized cohort summary. |
| 3 | `Partner_Referral` | EdTech & College Placement Cells | Give students real exposure to `LockService`, deduplication, and PII-safe schemas. | Decoupled verification portal link and sample rubric. |
| 4 | `Workflow_Audit` | Operations-Heavy Agencies | Eliminate duplicate client intake records using email/domain-key matching. | Blank copy of `Clean_Leads` / `Review_Needed` Sheet template. |
| 5 | `Partner_Referral` | Regional Tech Communities | Cross-promote open, zero-fee automation sprints with verifiable portfolios. | Community update links (WhatsApp channel / GitHub repo). |
