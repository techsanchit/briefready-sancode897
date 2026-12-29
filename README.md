# BriefReady — by Sancode897

Convert messy client messages from WhatsApp, email, or call notes into clear, editable, quote-backed project briefs — right in the browser, with no sign-in or external APIs.

Built solo by **Sanchit** (Team **Sancode897**) for **CodeOfDuty Hackathon — Round 2 (The Build)**.

- **Live App:** https://techsanchit.github.io/briefready-sancode897
- **Source Code:** https://github.com/techsanchit/briefready-sancode897

---

## Problem

Freelancers, solo developers, and small teams often receive vague project requests without page counts, exact features, content ownership, deadlines, or budgets. Guessing those details leads to scope creep, rework, and misaligned expectations.

## What BriefReady Does

BriefReady takes a raw client request and turns it into an organized, editable review workspace without silently inventing missing details:

1. **Client Request & Highlighted Source**
   - Paste any raw WhatsApp message, email, or note (or click one of 3 built-in samples: *Bakery Website*, *Salon Booking App*, *Coaching Landing Page*).
   - Switch between **Edit** mode and **Highlighted Source** mode to see color-coded confirmed details, unclear phrases, and vague terms inline.
   - Click any quote or vague term on the right to scroll to and pulse-highlight the exact source span on the left.

2. **Live Readiness Score & Requirement Review**
   - Dynamic `0–100` Readiness Score ring with live counters (`Confirmed`, `Unclear`, `Missing`, `Vague`).
   - Breaks requests into 8 categories: *Scope & Type*, *Pages & Features*, *Audience & Platform*, *Design & Style*, *Deadline & Timeline*, *Budget & Payment*, *Content & Assets*, and *Tech & Handover*.
   - Filter by status, change tags inline, edit summaries, delete items, or add requirements manually.
   - Flags 50+ common vague terms (such as `"ASAP"`, `"modern"`, `"simple"`, `"affordable"`, `"like Zomato"`, `"etc."`, and `"later"`) with plain-language explanations of why each creates scope risk.

3. **Editable Brief & Deliverables Checklist**
   - Generates an editable project brief built strictly from confirmed facts.
   - Explicitly marks unconfirmed areas as **`To be confirmed`** instead of guessing.
   - Interactive deliverables checklist with progress bar, completion checkboxes, editable items, and clickable `Confirmed` / `TBC` toggles.

4. **Prioritized Client Follow-Up Questions**
   - Creates editable follow-up questions prioritized as **High** or **Medium**.
   - Select/deselect questions and switch between **WhatsApp** and **Email** message templates with 1-click copy.

5. **Export & Print**
   - Copy the full brief as **Markdown**, download as **`.md`** or **`.txt`**, or use **Print / Save as PDF** (styled with a clean print layout).
   - Exported files include project attribution (`Generated with BriefReady (Sancode897)`).

---

## Tech Stack & Implementation

- **Pure HTML5, embedded CSS3, and vanilla JavaScript** in a single self-contained `index.html` file.
- **No external APIs, frameworks, CDNs, or backend** — deterministic rule-based parsing runs locally in the browser for instant load, offline use, and privacy.
- **Local Persistence:** Automatically saves workspace state via `localStorage` so edits survive page reloads.
- **Deployment:** Hosted on **GitHub Pages** directly from the `main` branch (`/` root).

## Project Structure

```text
briefready-sancode897/
├── index.html   # Complete self-contained BriefReady web app (HTML + CSS + JS)
└── README.md    # Project overview, features, and usage instructions
```

## How to Run Locally

No build step or installation required:

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
3. Paste a client message or load a sample, then click **Analyze Request** (or press `Ctrl + Enter` / `⌘ + Enter`).

## Current Limitations

- Rule-based extraction works best on English client requests (with a few common Hinglish urgency/budget words like `jaldi` and `sasta`). Very unusual phrasing or other languages may need quick manual edits using the inline controls.
- Data is stored locally in the current browser (`localStorage`), so briefs do not sync across devices automatically.

## Development Transparency

AI assistance was used during planning, UI/code generation, and documentation drafting. The final `index.html` runs deterministically without calling any AI API at runtime and has been set up and deployed as a working public GitHub Pages app.

---

**Team:** Sancode897 (Solo — Sanchit)  
**Hackathon:** CodeOfDuty Hackathon (We Code Coders) — Round 2
