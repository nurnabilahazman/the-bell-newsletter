# The Bell — Week 9 · November 15, 2026

>>>TAGLINE
Build. Ship. Earn.
>>>END

## 🛠️ SECTION 1 — Project of the Week

**Week 9 of 12: Receipt → Expense Spreadsheet**

*Image + data processing*

Paste the prompt below into Claude. Follow each step. You'll have a working tool by the end of the session.

>>>PROMPT
You are helping me build a Python tool that reads receipts from photos and saves the data to Google Sheets. Here is exactly what I need:

1. Accept an image file (JPG or PNG) of a receipt as input
2. Use a free OCR service (Tesseract) to extract the text from the image
3. Send the extracted text to Groq AI to parse: merchant_name, date, total_amount, currency, item_list (name + price for each item), payment_method
4. Save the structured data to a Google Sheet (one row per receipt, one tab for summary, one tab for itemised)
5. Also auto-categorise the expense (Food, Transport, Shopping, Bills, Entertainment, Other) based on merchant name
6. If a field can't be read clearly, mark it as 'CHECK' so I know to verify it manually
7. Use: pytesseract, Pillow, groq, gspread, python-dotenv

Please:
a) Write the complete script
b) How do I install Tesseract on a Mac (it is not a pip package)?
c) How do I improve OCR accuracy for blurry or crumpled receipts?
d) Show me how to test it with a sample receipt image
e) What are the limitations of free OCR vs paid services like Google Vision?
>>>END

>>>DOC
https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/section1_projects_guide.md
How to work with Claude on projects, common errors, and the 12-week learning arc.
>>>END

---

## 📦 SECTION 2 — 3 Products to Build This Week

One product per theme. Research done. Prompt ready. Just paste and create.

### 🗂️ Productivity & Trackers

**This week's product:** Paycheck-to-Paycheck Budget Tracker

**Store inspiration:** [“2024 2025 Budget Spreadsheet” — simple dark‑mode Google Sheet with clear monthly, annual, and paycheck tabs that reads like a dashboard](https://www.etsy.com/market/2024_2025_budget_spreadsheet)

**What buyers love:**
- Instant‑readable charts
- One‑click expense categories
- Mobile‑friendly layout

**Your edge — make it better:**
- Add a “Year‑End Review” tab with auto‑calculated savings targets
- Include conditional‑formatting for overspending alerts (red/green)
- Provide a printable PDF summary page in navy & gold for offline review

**How to build it in Canva:**
1. Open Canva → search "savings tracker" and pick a pastel‑colored template with progress bars
2. Add individual goal pages for up to 5 targets, each with target amount, deadline, and monthly contribution table
3. Insert a yearly overview sheet that aggregates all goals and total saved amount
4. Design a habit‑tracker style checklist for weekly saving actions
5. Export as PDF Print → upload to Etsy as a digital download

**Launch price:** $4.99
**Etsy title:** Savings Goal Tracker PDF Printable – Visual Planner for Holiday, Vacation & Emergency Savings
**Tags:** savings tracker, goal planner, budget printable, savings chart, money goals, financial planner, save money

[📋 View this week's full brief →](https://htmlpreview.github.io/?https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/current_productivity_brief.html)

### 📚 Language Learning

**This week's product:** Beginner Japanese Hiragana Workbook

**Store inspiration:** [“Complete Hiragana Bundle – Kira Pals” — bright, kid‑friendly PDF with traceable strokes and built‑in games that makes practice feel like play](https://www.etsy.com/market/hiragana_practice)

**What buyers love:**
- Trace‑over strokes
- Fun characters with cute mascots
- Printable on any printer

**Your edge — make it better:**
- Add a QR code linking to a 30‑second pronunciation audio clip for each character
- Include a “Mix‑Match” word‑building activity on the back of every page
- Provide a “Parent Guide” with progress tracking charts in navy/gold.

**How to build it in Canva:**
1. Open Canva → search "educational flashcard" template → select bright, child‑friendly layout
2. Add 30 cards, front side with an illustrated body part label in Noto Sans, back side with pronunciation guide and English equivalent
3. Use simple icons and pastel colors, ensuring diacritics show correctly in Noto Sans
4. Include a QR code linking to audio pronunciation for each term
5. Export as PDF Print → upload to Etsy as a digital download

**Launch price:** $3.99
**Etsy title:** Spanish Body Parts Flashcards – Printable PDF for Kids & Adults
**Tags:** spanish body parts, flashcards pdf, language teaching, spanish kids, vocab cards, learn spanish, digital printable

[📋 View this week's full brief →](https://htmlpreview.github.io/?https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/current_language_brief.html)

### 👶 Children's Activities

**This week's product:** Scissor Skills Practice Sheets

**Store inspiration:** [“My First Busy Book” — a colorful, 33‑page printable busy book that mixes cutting tasks with simple puzzles, driving high engagement for toddlers](https://www.etsy.com/market/busy_book_best_seller)

**What buyers love:**
- Large bold lines for easy cutting
- Simple shapes that build confidence
- Ready‑to‑print PDF that fits on Letter paper

**Your edge — make it better:**
- Add a “Progress Sticker” printable page for kids to affix after each completed sheet
- Include a QR code linking to a 15‑second safety video on proper scissor handling
- Offer a 3‑size set (small, medium, large) in one bundle for $12.99, catering to different motor‑skill levels.

**How to build it in Canva:**
1. Open Canva → search "cutting worksheet template" → choose a landscape 8.5×11 layout
2. Design 10 progressive sheets: straight lines, curves, zig‑zags, simple shapes, and themed pictures (e.g., boats, stars)
3. Add bold, dotted cut lines and a small illustration showing the direction of the cut
4. Place a header with age suggestion and a space for the child's name on each sheet
5. Export as PDF Print → upload to Etsy as a digital download

**Launch price:** $4.99
**Etsy title:** Scissor Skills Practice Sheets PDF for Ages 3-5 – Printable Cutting Worksheets
**Tags:** scissors, cuttingsheets, preschool, fine motor, printable, kidsactivity, handwriting

[📋 View this week's full brief →](https://htmlpreview.github.io/?https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/current_brief.html)

---

## 🚀 SECTION 3 — SaaS: Bell Transcript

*YouTube & Podcast Summaries in Seconds*

**Phase:** Growth · Week 8 of 8

**This week's task:** First revenue review — how many free users, how many paid, what do they say, what to improve


>>>DOC
https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/section3_saas_guide.md
Full Bell Transcript roadmap, tech stack, competitor analysis, and how to get first customers.
>>>END

---

## ⚡ SECTION 4 — Quick Wins This Week

**1. Polish the Visuals** — Add a preview image that shows each sheet filled in with sample cuts and a gold‑bordered tracker – buyers can instantly see the finished look.

**2. Price for Value** — List the Scissor Skills Pack at $12.99 and create a “Buy 2, Get 10% Off” bundle with a matching “Coloring Practice Sheets” product to boost average order value.

**3. Launch with a Hook** — Post a short TikTok demo of a child cutting the shapes while you narrate the safety tips; pin the video to your Etsy shop’s banner to drive traffic and first‑sale conversions.

---

*The Bell drops every week. Reply "unsubscribe" to leave.*