# CV Machine

**Status: ✅ Operational — in active daily use**

---

## What it does

Takes a job advertisement and produces a tailored .docx CV using one of two master templates. 14-step workflow from JD decoding through to validated file output.

---

## The 14 Steps

1. **Role Intelligence** — JD decoding. Tier 1/2/3 evidence mapping. Structural priority analysis and implicit signal reading.
2. **Master CV selection** — Master 1 (HR Leadership) or Master 2 (Talent Specialist) based on role type.
3. **Pre-edit match score** — 1–100 with strengths/gaps breakdown before any edits.
4. **Keyword gap analysis** — Keywords present in master / missing / top 3–5 priority gaps to close.
5. **Results Bank prompts** — 2–3 targeted questions from JD priorities before proposing edits. New material added to Results Bank.
6. **Underselling audit** — Scan Results Bank for strong achievements absent or underweighted in master.
7. **Stretch framing proposals** — Flagged with ⚡, require explicit approval before execution.
8. **Gap bridge proposals** — Flagged with 🔶, require explicit approval before execution.
9. **3-perspective stress-test** — Every bullet reviewed from: Recruiter (ATS + 6-second scan) / Hiring Manager (seniority + impact) / Future Boss (solves my specific problem).
10. **AI language audit** — Eliminate: spearheaded, leveraged, fostered, orchestrated, utilised, championed, transformative, robust, streamlined, and equivalents.
11. **Career Profile full rewrite** — Extract actual XML text. Rewrite from scratch against specific JD. Every sentence maps to a stated JD priority.
12. **Bullet relevance review** — Rewrite or remove least relevant bullets. Primary length management lever.
13. **Voice preservation check** — Outcomes-first, specific numbers, no jargon not in the JD. "Could anyone else in HR have written this?"
14. **Post-edit match score** — Updated 1–100 with revised strengths/gaps.

---

## Hard Rules

- Always use uploaded binary .docx masters as base — never reconstruct from scratch
- Unpack XML → surgical `str_replace` edits → repack with `--original` flag
- Match score produced before edits and after every round of changes
- No two bullets within any role section may open with the same word or phrase
- All stretch framings and gap bridges require explicit approval before execution
- Factual defensibility is the standard — no overclaiming
- Career Profile must be genuinely rewritten, not lightly adjusted

---

## Known Master CV Defects (correct on every tailoring pass)

- Tange "Orchestrated" — AI language flag, replace
- Tange missing retention metric
- Danfoss garbled sentence
- Dacapo generic bullet
- Danfoss "Leveraged" — AI language flag, replace
- "12+ years" must always read "15+ years"

---

## CV Length Target

~2.5 pages. Standing rules:
- Danfoss: max 3 bullets
- Dacapo: max 1 bullet
- Tange: max 3 bullets
- Credentials list: consolidated to Hogan / Prince2 / Lean Master + "additional psychometric certifications"

---

## Cover Letter Rules

- Three paragraphs max
- No bullets, no dashes as list markers, no em dashes anywhere, no "moving forward"
- Prose only
- Always use SHORT version of proof points — never the long retrospective form
- Forward claim first, evidence second
- No CV summary sentences

---

## Master CVs

- `Master_1_HR_Leadership.docx` — HR Manager, HRBP, Head of HR, People & Culture leadership
- `Master_2_Talent_Specialist.docx` — Talent Manager, Talent COE, L&D Director, Performance Management lead

---

## Scoring Framework

| Score | Assessment |
|---|---|
| 85–89 | Strong / competitive range |
| 80–84 | Solid, cover letter support needed |
| 75–79 | Stretch |
| Below 75 | Generally not worth tailoring effort |

Threshold for proceeding to tailoring: **75/100**

---

## Docx Workflow Scripts

Located at `/mnt/skills/public/docx/scripts/office/`

- `unpack.py` — unpacks .docx to XML
- `pack.py` — repacks with `--original` flag (required)
- `validate.py` — validates output before delivery

Valid binaries must come from fresh uploads via `/mnt/user-data/uploads/` — project files are text/markdown exports, not usable binaries.
