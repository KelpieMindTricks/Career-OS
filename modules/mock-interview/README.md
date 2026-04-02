# Mock Interview

**Status: 🔷 Concept defined — not yet built**

---

## What it does

AI-led recorded practice interview. Real conversation, audio/video via browser, moment flagging during the session.

---

## Planned Features

- AI interviewer that adapts follow-up questions based on answers given
- Audio/video recording via browser (no external tool required)
- Manual moment flagging during session (user marks moments they want to review)
- AI moment flagging — detects hedging, vague answers, missed metrics, over-long responses
- Session saved and passed to Interview Debrief module

---

## Build Dependencies

- Interview Prep (stories and anticipated questions feed the AI interviewer)
- Results Bank (AI knows what strong answers should look like)

---

## Next Steps

Architecture decision: browser-based recording approach. WebRTC vs MediaRecorder API.
