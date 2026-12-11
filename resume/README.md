# Resume PDF — maintainer checklist

**Canonical download URL:** [2026_Arthur_Setiawan_Resume.pdf](https://arthursetiawan.github.io/resume/2026_Arthur_Setiawan_Resume.pdf)

**Site mirror:** Personal and showcase projects are described on [Work → Personal projects](https://arthursetiawan.github.io/work.html#personal). Keep the PDF **Projects** (or equivalent) section aligned with that page — six open builds, no proprietary PACCAR metrics in project bullets.

This environment holds a **binary PDF only**; regenerate from your source (Word, Google Docs, LaTeX, etc.) locally and commit the updated file here.

---

## Before each application

1. Download the latest PDF from the URL above (not an older local export).
2. Open [work.html#personal](https://arthursetiawan.github.io/work.html#personal) and confirm all six cards match what you attach.
3. Use the **same** PDF for every packet in that campaign.
4. Do **not** add PACCAR proprietary architecture, unreleased product names, or metrics that are not already on the public resume unless approved.

---

## PDF gap (Dec 2026)

Current `2026_Arthur_Setiawan_Resume.pdf` includes **education, experience, and skills only** — no **Personal projects** section. Add one when you next export.

### Six projects to list (order matches site)

| # | Display name | GitHub | Honest one-liner (resume / cover letter) |
|---|--------------|--------|----------------------------------------|
| 1 | Tawarkan | [tawarkan](https://github.com/arthursetiawan/tawarkan) | Marketplace bargaining and bidding prototype with live static demo. |
| 2 | MotorMarket | [motormarket](https://github.com/arthursetiawan/motormarket) | Enthusiast vehicle marketplace and auction listing UX. |
| 3 | DriveQuest | [car_recommender](https://github.com/arthursetiawan/car_recommender) | Multi-attribute car recommendation (hex scoring, operational and lifestyle criteria). |
| 4 | Automotive Dynamic Pricing Engine | [automotive-dynamic-pricing-engine](https://github.com/arthursetiawan/automotive-dynamic-pricing-engine) | Synthetic production-style pricing API: ML win-probability plus deterministic margin/tariff guardrails (FastAPI, scikit-learn, Docker, CI). |
| 5 | GenAI Unstructured Quote Extractor | [genai-unstructured-quote-extractor](https://github.com/arthursetiawan/genai-unstructured-quote-extractor) | Structured extraction from messy quote documents; Pydantic validation and fuzzy catalog reconciliation on synthetic PDFs (rapidfuzz; portfolio mock demo). |
| 6 | Dealer-Counter AI | [vehicle-negotiator-engine](https://github.com/arthursetiawan/vehicle-negotiator-engine) | Dealer worksheet fee audit and negotiation guardrails; FastAPI pipeline on synthetic worksheets (portfolio UX mock for discovery flows). |

**Do not invent:** fake production traffic, customer counts, or employer IP on these lines. Live demos at `arthursetiawan.github.io` include **interactive mocks** where noted on the site — say so if a recruiter asks.

---

## Optional resume tweaks (only if true in source doc)

- **Skills:** Add FastAPI / Streamlit under projects only if you keep them on the skills block after export (About page is resume-backed).
- **Showcase repos:** Repos are public; prefer linking GitHub URLs in the PDF project lines.

---

## Publish steps

1. Export PDF → replace `resume/2026_Arthur_Setiawan_Resume.pdf` (keep filename unless you intentionally version, e.g. `2027_…`).
2. If the filename changes, update links in `index.html`, `about.html`, `work.html`, and root `index.html`.
3. Commit, push `main`, verify embed on [resume/index.html](https://arthursetiawan.github.io/resume/).

---

*Aligned with Project doc `application-projects-resume-sync.md` and `repo-program-registry.md`.*