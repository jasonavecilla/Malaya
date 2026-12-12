# Malaya — Burn After Writing

A minimalist ephemeral venting web app built with HTML, Tailwind CSS, and Vanilla JavaScript where you can write down what is weighing on you and let it go—either **burn** (`🔥`) or **cast into the wind** (`🍃`)—without leaving a trace[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span).

**Live Demo:** [https://malaya.avecillajason77.workers.dev/](https://malaya.avecillajason77.workers.dev/)

---

## Key Features

* **Zero Storage & Privacy-First:** No database, no backend server storage, no cookies, and no analytics. Whatever you write stays only in the active browser tab's memory and is permanently cleared after the release animation finishes[span_2](start_span)[span_2](end_span).
* **Two Release Modes ("Burn" and "Cast into the Wind"):**
  * **Sunugin / Burn (`🔥`):** Features a CSS burn animation, floating embers/particles on an HTML5 `<canvas>`, and a synthesized crackle/burn sound effect[span_3](start_span)[span_3](end_span).
  * **Itapon sa Hangin / Cast into the Wind (`🍃`):** Features a wind-drift animation, drifting particles on `<canvas>`, and a synthesized wind sound effect[span_4](start_span)[span_4](end_span).
* **Procedural Ambient Soundscapes (Web Audio API):** Built-in **Rain (`🌧️`)** and **Fire (`🔥`)** audio loops generated directly in the browser using the Web Audio API with no external audio files required[span_5](start_span)[span_5](end_span).
* **Guided Writing Prompts & Live Word Counter:** Includes rotatable reflection prompts (`Palitan ↻`) and a live word counter[span_6](start_span)[span_6](end_span).
* **Security & Privacy Headers:** Includes a `_headers` file configuring `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and `Permissions-Policy: interest-cohort=()`[span_7](start_span)[span_7](end_span).

---

## Project Structure

* `index.html` — Complete single-file application (UI, animations, `<canvas>` particle effects, and Web Audio API soundscapes)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)
* `_headers` — Custom HTTP security and privacy headers for static hosting[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)
* `README.md` — Project documentation[span_12](start_span)[span_12](end_span)

---

## Running & Deployment

### Local Usage
1. Download or clone the project files into a folder[span_13](start_span)[span_13](end_span).
2. Open `index.html` directly in any modern web browser, or serve it with a local static server if preferred[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).

### Deployment on Cloudflare
This app is hosted at [https://malaya.avecillajason77.workers.dev/](https://malaya.avecillajason77.workers.dev/) and can be deployed as static assets on Cloudflare:
1. Prepare the folder containing `index.html` and `_headers`[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span).
2. In the **Cloudflare Dashboard** -> **Workers & Pages**, create a new deployment/project and upload your static files (or deploy via Wrangler CLI)[span_19](start_span)[span_19](end_span).

---

## Privacy & Support Note
**Malaya** is a creative space for temporary emotional release—it is not a substitute for professional mental health care or support if you need someone to talk to[span_20](start_span)[span_20](end_span).
