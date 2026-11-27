# Case 01: The Polite Scraper

**Repo:** https://github.com/nyhalraza/the-polite-scrapper

## Problem
AI systems depend on reliable data, but careless scrapers crash on one bad page,
hammer websites, and store unchecked data. I needed a scraper that collects data
respectfully and proves it worked.

## What I did
Built a Python pipeline (fetch, extract, normalize, validate, store, report) that
collects 60 books from a practice sandbox. It sends an honest user-agent, waits
between requests, uses timeouts, and caches pages so re-runs don't touch the site.
Every record is checked with a Pydantic schema before storage. A broken page is
logged and skipped, with one retry only for timeouts and 5xx errors, and each run
ends with a JSON report.

## What came of it
60 valid, unique records with 0 invalid. A rerun gives the same 60 with no duplicates,
mostly from cache, and a deliberately broken URL was skipped without crashing the run.
Lesson: treat every web page as untrusted input, and make every run report on itself.