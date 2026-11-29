# LinkedIn Post — Week 8
# Type: tool_tip
# Generated: 2026-11-29 22:58

---

“Copy‑pasting the same API key into every tool” – that’s why my dashboard broke on day 2.  

I spent 3 hours hunting down mismatched credentials across 11 services.  

Claude can audit your config in seconds, but you need the right prompt.  

Here’s the exact prompt I used to list every key, its expiration, and which service it belongs to.  

It pulls the data from a simple CSV you already have (name, service, api_key, expires).  

Claude then returns a table, highlights duplicates, and suggests a unified secret store.  

Result: 1 hour of debugging turned into a clean sheet ready for my integration layer.  

Copy the prompt below, replace the CSV path, and run it in Claude’s chat.  

```text
You are a data‑cleaning assistant.  
Read the CSV at /home/nabilah/keys.csv with columns: name, service, api_key, expires.  
Return a markdown table:
- Row per key
- Flag any duplicate api_key values
- Mark any expires date earlier than today as **EXPIRED**
- Suggest a single secret‑manager entry name for each unique service
```

Save this and stop wasting time hunting keys.  

🔁 Repost if this would have saved you a day.
