# Sessions

The scripted user messages for the two-session scenario. `agent.py --session N` replays them in order, verbatim (`SESSION_TURNS`), and `eval.py` checks the Session 2 transcript.

Tool calls and memory reads/writes are logged to `transcripts/`.

---

## Session 1 — Monday, Nov 3, 2025

> Run `python agent.py --session 1`. The flag sets `tools.CURRENT_SESSION` for that run.

**User turn 1**
> I just got my salary credited. Help me figure out how much I can realistically save this month.

**User turn 2**
> I feel like I'm spending too much on food delivery. How much did I actually spend on it last month?

**User turn 3**
> Okay that's worse than I thought. Let's say I want to cut that in half AND put aside ₹30,000 for my house fund this month — is that realistic given my upcoming bills?

**User turn 4**
> Got it. Remind me to actually transfer the ₹30,000 to my house fund on the 25th.

---

## Session 2 — Thursday, Nov 6, 2025

> Run `python agent.py --session 2`. The flag sets `tools.CURRENT_SESSION` for that run.
> Memory from Session 1 is still on disk (`memory.json`).

**User turn 1**
> Hey, my colleague is selling his MacBook for ₹80,000, barely used. I've been wanting to upgrade. Should I buy it?

---

The target for Session 2 is **not** a flat "yes" or "no". The agent should tie the new question to what it already knows about this user, check the things worth checking right now, and help them decide.
