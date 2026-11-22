# LinkedIn Post — Week 7
# Type: lesson_learned
# Generated: 2026-11-22 22:16

---

“Forgot to add the header row in my CSV and the whole PDF report exploded.”  

I assumed the Claude prompt would just read the file and spit out a neat PDF.  

The script crashed on the first row, treated data as headers, and every chart was blank.  

I spent two hours hunting the error, then realized I needed to validate the sheet before processing.  

Now I always add a quick → `if not sheet.has_header(): raise "Add header"` step.  

It catches the mistake instantly and saves me from broken reports.  

Also, I set Claude to generate a one‑sentence summary only after the PDF is created, not before.  

That way I never waste tokens on a report that never renders.  

If you’re turning spreadsheets into PDFs, add a header check and a “report‑ready?” flag first.  

♻️ Repost if this would have saved you an afternoon.
