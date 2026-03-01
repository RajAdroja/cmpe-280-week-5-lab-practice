# Week 5 Demos — Instructor README

This bundle supports the Week 5 class: **AJAX & JSON APIs; Fetch pattern & Error UX**.

## Structure
```
week5_demos_full/
  student/        # Starter files with TODOs for students
  solutions/      # Completed reference implementations
  sample_users.json
  sample_weather.json
  README.md
  Student_Practice_Guide.md
```
Open each HTML file directly in a modern browser (no build needed). All external APIs are public and CORS-friendly. Offline fallbacks use the provided `sample_*.json`.

## Suggested Live Flow (hybrid interleaving)
1. **fetch_post.html** — basic fetch + render (Micro-Lab 1)
2. **fetch_error.html** — `response.ok` and inline error (Micro-Lab 2)
3. **fetch_retry.html** — exponential backoff (concept + walkthrough)
4. **fetch_abort.html** — `AbortController` cancel (Micro-Lab 3 add-on)
5. **fetch_search.html** — spinner + debounce (demo or guided)
6. **weather_widget.html** — Capstone Lab 1
7. **search-as-you-type** (extend fetch_search.html) — Capstone Lab 2

## Socratic Questions
- What does `response.json()` return? Why is `await` required?
- Does `fetch` reject on HTTP 404? Why not?
- When should a retry pattern be used? When is it harmful?
- How would you design error UX for slow 3G? For offline?
- What’s the difference between **network** errors and **HTTP** errors?

## Common Pitfalls
- Forgetting `await response.json()` (seeing a Promise instead of data)
- Handling 404 like a thrown error (missing `!response.ok` check)
- Missing `Content-Type: application/json` for POSTs
- Spinner that never hides on error paths
- Debounce that loses the last keystroke or fires too often

## Timeboxing Tips
- Micro-labs: 5–10 minutes each. Show 1–2 volunteer solutions.
- Capstone labs: 20–25 minutes. Circulate to unblock students early.
- Keep a “parking lot” for CORS and security deep dives (Week 11).
