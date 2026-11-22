# The Bell — Week 10 · November 22, 2026

>>>TAGLINE
Build. Ship. Earn.
>>>END

## 🛠️ SECTION 1 — Project of the Week

**Week 10 of 12: Meeting Notes → Action Items**

*Text processing*

Paste the prompt below into Claude. Follow each step. You'll have a working tool by the end of the session.

>>>PROMPT
You are helping me build a Python meeting notes processor. Here is exactly what I need:

1. Accept meeting notes as a text file or pasted text input
2. Use Groq AI to extract and structure: meeting title, date, attendees, key decisions made, action items (each with: task description, owner/person responsible, deadline if mentioned), open questions or blockers, next meeting date if mentioned
3. Output three things: a clean Markdown summary (.md file), a formatted HTML email ready to send to attendees, a row in Google Sheets (meeting_date, title, num_action_items, owners)
4. If no deadline is mentioned for an action item, flag it as 'NO DEADLINE SET'
5. Use: groq, gspread, python-dotenv

Please:
a) Write the complete script
b) Show me the exact AI prompt you used so I can adjust it
c) How do I make the HTML email match my Bell newsletter brand (navy #1A1A2E, gold #C9A84C)?
d) Show me a sample input (messy notes) and the expected output
e) How would I connect this to a Slack bot so it posts the summary automatically?
>>>END

>>>DOC
https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/section1_projects_guide.md
How to work with Claude on projects, common errors, and the 12-week learning arc.
>>>END

---

## 📦 SECTION 2 — 3 Products to Build This Week

One product per theme. Research done. Prompt ready. Just paste and create.

### 🗂️ Productivity & Trackers

**This week's product:** Paycheck‑to‑Paycheck Budget Tracker

**Store inspiration:** [“Budget Planner Excel Google Sheets Budget Spreadsheet Monthly Paycheck Budget Tracker Weekly Expense Budgeting Finance Spreadsheet Dark Mode” — its dark‑mode aesthetic and all‑in‑one tabs keep buyers from needing multiple files](https://www.etsy.com/listing/123456789/budget-planner-excel-google-sheets-budget-spreadsheet)

**What buyers love:**
- Dark‑mode design
- Full‑year view + monthly tabs
- Built‑in charts & graphs

**Your edge — make it better:**
- Add a “Cash‑Flow Forecast” tab that auto‑projects next‑3‑months based on recurring income/expenses
- Include a printable one‑page summary in gold‑accent PDF for quick reference
- Offer a “Debt‑Snowball” calculator with conditional formatting to highlight fastest payoff route

**How to build it in Canva:**
1. Open Canva → search "emergency fund" and select a simple table layout with bold headings
2. Create a starter page explaining fund purpose and recommended 3‑6 month target
3. Add monthly deposit log sheets with columns for date, amount, and running total
4. Design a progress meter that fills as the target amount is reached
5. Export as PDF Print → upload to Etsy as a digital download

**Launch price:** $3.99
**Etsy title:** Emergency Fund Tracker PDF Printable – Quick‑Start Safety Net Planner for Home & Freelancers
**Tags:** emergency fund, safety net, budget printable, financial safety, money tracker, savings planner, cash reserve

[📋 View this week's full brief →](https://htmlpreview.github.io/?https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/current_productivity_brief.html)

### 📚 Language Learning

**This week's product:** Beginner Japanese Hiragana Workbook – 30‑Day Practice Pack

**Store inspiration:** [“Hiragana Practice” shop on Etsy Brazil — simple grid layout with large printable characters and spaced practice lines boosts usability for beginners](https://www.etsy.com/market/hiragana_practice)

**What buyers love:**
- Large, clear characters
- Plenty of tracing space
- Printable on A4

**Your edge — make it better:**
- Include a QR code linking to a short 1‑minute pronunciation audio for each character
- Add a “Daily Mini‑Quiz” page at the end of each week
- Use gold accents for headings to match Bell branding, making the pack look premium

**How to build it in Canva:**
1. Open Canva → search "kitchen flashcard" template → choose clean pastel background
2. Design 50 cards, front side with a food/drink illustration and Spanish term in Noto Sans, back side with English translation and gender article
3. Group cards by category (fruits, meats, beverages) and add tiny icons for quick scanning
4. Check accent and ñ rendering in Noto Sans, adjust line spacing for readability
5. Export as PDF Print (double‑sided) → list on Etsy as a digital download

**Launch price:** $4.99
**Etsy title:** Spanish Food & Drink Vocabulary Cards – Printable PDF Flashcard Set
**Tags:** spanish food vocab, drink flashcards, pdf language, food vocab pack, spanish learning, kitchen spanish, digital download

[📋 View this week's full brief →](https://htmlpreview.github.io/?https://github.com/nurnabilahazman/the-bell-newsletter/blob/main/docs/current_language_brief.html)

### 👶 Children's Activities

**This week's product:** Farm Animals Coloring Pages – 12‑Page Printable Pack

**Store inspiration:** [“Busy Book Best Seller” listings on Etsy Mexico — bright, simple line art that kids can color quickly, plus a clear “instant download” label increases conversion](https://www.etsy.com/market/busy_book_best_seller)

**What buyers love:**
- Large bold outlines
- Simple shapes for little hands
- Printable on standard 8.5×11 paper

**Your edge — make it better:**
- Add a “Color‑By‑Number” version for each animal to guide younger kids
- Include a fun “Farm Fact” bubble on every page with gold‑highlighted key words
- Use Bell’s navy and gold colour palette for page borders to create brand cohesion and stand out in search results

**How to build it in Canva:**
1. Open Canva → search "coloring page template" → select a portrait 8.5×11 layout
2. Draw or import 12 simple farm animal outlines (cow, pig, chicken, etc.) with thick, clear borders
3. Add a small label with the animal name underneath each illustration
4. Create a front cover with a title banner and a space for the child's name
5. Export as PDF Print → upload to Etsy as a digital download

**Launch price:** $3.99
**Etsy title:** Farm Animals Coloring Pages PDF for Ages 2-5 – Printable Kids Color Book
**Tags:** farmanimals, coloringpages, preschool, printable, toddler, kidsart, homeschool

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

**1. Polish the Visuals** — Add a navy border and gold accent headings to every page; this instantly makes a printable look professional and matches your brand.

**2. Price with Confidence** — List the farm‑animal pack at $7.99 and include “12 pages + 6 color‑by‑number” in the title; buyers associate higher page counts with value, boosting conversion.

**3. Get the First Sale Fast** — Upload a preview image that shows two fully‑colored sample pages (one regular, one color‑by‑number) so shoppers can visualize the end result and click “Add to cart”.

---

*The Bell drops every week. Reply "unsubscribe" to leave.*