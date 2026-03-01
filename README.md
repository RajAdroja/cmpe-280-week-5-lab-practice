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





<img width="1920" height="1080" alt="Screenshot 2026-02-28 at 6 06 28 PM" src="https://github.com/user-attachments/assets/5adf6b19-d852-4241-b356-141469d255e6" />

<img width="1920" height="1080" alt="Screenshot 2026-02-28 at 6 06 11 PM" src="https://github.com/user-attachments/assets/b6ef5237-0598-4c7f-9a32-f469506775be" />

<img width="1920" height="1080" alt="Screenshot 2026-02-28 at 6 05 57 PM" src="https://github.com/user-attachments/assets/e005ada1-6ba6-4387-bad7-b09093cd3e42" />

<img width="1920" height="1080" alt="Screenshot 2026-02-28 at 6 05 50 PM" src="https://github.com/user-attachments/assets/8adf6fe9-a4dd-48e6-870a-15b9e8ddba30" />

<img width="1920" height="1080" alt="Screenshot 2026-02-28 at 6 05 44 PM" src="https://github.com/user-attachments/assets/009212b5-1df7-4e8e-802e-8b1ef3bea971" />

<img width="1920" height="1080" alt="Screenshot 2026-02-28 at 6 05 30 PM" src="https://github.com/user-attachments/assets/7146e6df-c65b-441b-b3bf-b09362891d5e" />







