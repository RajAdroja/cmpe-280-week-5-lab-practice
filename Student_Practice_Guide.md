# Week 5 — Student Practice Guide

## Micro-Lab 1 — Basic Fetch
Open **student/fetch_post.html** and implement `fetch()` to load a post by ID:
- URL: `https://jsonplaceholder.typicode.com/posts/{id}`
- Render `title` and `body` into `#output`
**Stretch:** handle `!response.ok` with a friendly error.

---

## Micro-Lab 2 — Error UX
Open **student/fetch_error.html** and implement `load()`:
- If `response.ok === false`, show an inline `.error` message.
- Else, pretty-print the JSON into `<pre>`.
**Stretch:** catch and display **network** errors.

---

## Retry + Cancel (reference)
Open **student/fetch_retry.html** and **student/fetch_abort.html** and complete TODOs:
- Implement exponential backoff retry (max 3 attempts).
- Use `AbortController` to cancel a slow request.

---

## Micro-Lab 3 — Spinner + Debounce
Open **student/fetch_search.html** and:
- Show `#spinner` while loading data.
- Implement input **debounce** (~300ms).
- Fetch users, filter by name, render `<li>`.
**Stretch:** If network fails, load `../sample_users.json` as offline fallback.

---

## Capstone Lab 1 — Weather Widget
Open **student/weather_widget.html**:
1) Geocode the city (Open-Meteo geocoding API)
2) Fetch current weather (temperature, humidity, wind)
3) Render into the card; show errors inline
**Offline fallback:** Use `../sample_weather.json`.

---

## Capstone Lab 2 — Search-as-you-type
Extend **student/fetch_search.html**:
- Keep the spinner responsive
- Add a retry button if fetch fails
- Add input **debounce**
**Stretch:** Add empty-state (“No matches”) and network-state banners.
