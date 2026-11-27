# How to add the next case study

**Where it goes:** the `cases/` folder in my `ai-engineer-portfolio` GitHub repo
**File pattern:** `case-02-agentweather.md`, then `case-03-...` and so on, numbered in order
**Index:** add a one-line link to the new case in the "Cases" list in `README.md`

## Steps (about 30 minutes)

1. Open my Claude Project and say: "New case study: AgentWeather."
   It already knows my voice, stack and identity kit, so this is a short conversation, not a rebuild.
2. Answer the three beats in 2-3 sentences each:
   - **Problem:** What was missing or broken, and for whom?
   - **What I did:** The key decisions and tools I used (not every step).
   - **What came of it:** A real result: a number, a working link, or a lesson learned.
3. Create `cases/case-0X-name.md` and paste the three beats in.
   Add one proof: a repo link, live link, screenshot or output.
4. Add a one-line link to the new case in the README's "Cases" list.
5. Commit with the message `Add case: <name>`, push, and open the GitHub page to check the link works.
6. Set the reminder for the following case.

## Next piece

**AgentWeather**: a serverless machine learning pipeline that forecasts six weather and
air-quality metrics 24 hours ahead. It has a LangGraph agent layer (forecast, alerts,
news-style report, drift monitoring), a Hopsworks feature store, GitHub Actions
automation and a deployed dashboard.

## Reminders (phone calendar)

- **Check-in:** "AgentWeather progress: is the dashboard deployed?"
  Thursday 3 December 2026, repeating every 2 weeks.
- **Write-up:** "Add AgentWeather case study to portfolio"
  Set for 5th January, 2027 and move it if needed.

Evidence: see `reminder1.png` & `reminder2.png` in this repo.

## Claude Project

I keep my Claude Project (not renamed or deleted). This note and the AgentWeather
brief are saved in its project knowledge, so future case studies are cheap to write.

Claude Project: AI Engineer Portfolio, with instructions and 3 knowledge files (screenshot: ss.png).