# LinkedIn Post — Week 9
# Type: building_from_zero
# Generated: 2026-12-06 23:02

---

My dashboard crashed at 3 am, wiping out the only data I’d managed to pull together.  

I spent the day re‑building the 11‑tool integration from scratch, using Claude to write the API calls.  

The first tool—Google Sheets—refused to authenticate. Turns out I’d hit the daily quota for OAuth tokens. A quick prompt to Claude gave me a fresh token in 2 minutes.  

Next, I linked Notion. The API returned “invalid request” because I missed a required field name. Claude suggested the exact field, I added it, and the record appeared instantly.  

The biggest surprise: the entire dashboard loads in 7 seconds on my laptop, even with all 11 services pinging. Not a polished UI, just a simple HTML page, but the speed feels legit.  

Revenue review this week: 12 free users, 0 paying. All said the dashboard is “promising” but need more widgets. I’ve added a feedback form to capture that directly.  

Lesson? Expect the crash, expect the quota limits, and lean on Claude for fast fixes.  

♻️ Repost if you’ve ever lost a night’s work to a tiny API error.
