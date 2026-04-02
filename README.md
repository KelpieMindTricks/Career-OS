# Career OS

A personal career intelligence system — built module by module. Not a job board aggregator. A tool that excavates real evidence, produces tailored applications, prepares you for interviews, and eventually supports coaches and outplacement professionals at scale.

---

## Architecture

```
Career OS
│
├── Results Excavator        → surfaces real, defensible achievements from memory
├── CV Machine               → tailors CVs to specific job ads, 14-step workflow
├── Interview Prep           → STAR mapping, question anticipation, story coverage
├── Mock Interview           → recorded AI-led practice sessions
├── Interview Debrief        → clip review, AI analysis, re-record
├── Career Coaching          → longitudinal meta-layer (built last)
└── Coach Platform           → B2B dashboard for outplacement firms and coaches
```

The consumer product (Excavator → CV → Interview arc) and the B2B product (Coach Platform) share the same engine.

---

## Module Status

| Module | Status | Notes |
|---|---|---|
| Results Excavator | ✅ Built — ready to test | v5. Voice + text hybrid. All features integrated. |
| CV Machine | ✅ Operational | 14-step workflow. In active daily use. |
| Interview Prep | 🔷 Designed — not built | STAR mapper, question anticipator, weak answer detector |
| Mock Interview | 🔷 Concept defined | AI-led recorded practice, moment flagging |
| Interview Debrief | 🔷 Concept defined | Clip review, AI analysis, re-record and compare |
| Career Coaching | ⬜ Early concept | Longitudinal meta-layer. Built last. |
| Coach Platform | 🔷 Commercial model defined | B2B dashboard. Architecture not yet designed. |

---

## Build Order

1. Test Results Excavator (v5 already built)
2. Interview Prep
3. Mock Interview + Debrief
4. Coach Platform
5. Career Coaching (depends on data from all other modules)

---

## Commercial Model

**Consumer layer** — individuals use the full arc self-serve. Affordable, scalable, available at any hour.

**Coach layer (B2B)** — career coaches and outplacement firms buy access. Clients do the sessions; coaches review AI-pre-analysed results, add human judgment on top, and deliver personalised debrief back to the client. The AI handles first-pass analysis; the coach handles the layer that requires human expertise. Coaches take on more clients without burning out.

Outplacement firms have procurement budgets. B2B is where revenue scales.

---

## Naming

"Career OS" is heavily used as a product name elsewhere. Repo and domain decisions pending a final product name decision.

---

## Version Control

All module versions tracked via Git. To roll back to a previous version of any module:

```bash
git log modules/[module-name]/          # see version history
git checkout [commit-hash] -- modules/[module-name]/   # restore any version
```

Never delete old versions — commit and move forward.

---

## Stack (TBD)

No decisions locked yet. Current prototypes are React/JSX artifacts. Web product stack to be determined when moving from prototype to production.
