<p align="center">
  <img src="banner.svg" alt="Sana — a daily checklist for your supplements and medicine" width="100%">
</p>

<p align="center">
  <em>Mens sana in corpore sano.</em><br>
  A daily checklist for your supplements and medicine — with the reasons you take each one.
</p>

<p align="center">
  <img alt="One HTML file" src="https://img.shields.io/badge/build-none-DCA24F?style=flat-square">
  <img alt="Dependencies" src="https://img.shields.io/badge/dependencies-0-86A585?style=flat-square">
  <img alt="Offline" src="https://img.shields.io/badge/works-offline-86A585?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-948870?style=flat-square">
</p>

<p align="center"><a href="https://lorenzdm93.github.io/Sana-Supplement-Tracker/"><b>▶ Live demo</b></a> 

---

## What it is

Sana is a supplement and medicine tracker that fits in a single HTML file. Check off each dose as you take it, switch between saved **stacks** depending on the day, and look back over weeks and months to see how consistently you actually kept to the plan.

It also answers the question that most trackers ignore: **why am I taking this?** Every compound in the built-in library comes with a plain-language description, what it's taken for, typical dosing, how to take it, and what's worth knowing before you do.

> **This is a tracker and a general reference — not medical advice.** Talk to a doctor or pharmacist before you start, stop, or combine supplements or medicines, especially when pregnant, nursing, on other medication, or managing a health condition.

---

## Features

### Stacks you can swap — or run together

A stack is a saved regimen. Sana ships with three to start — **Daily Foundation**, **Mind**, and **Sport** — and you can rename, restyle, or rebuild any of them, or add your own.

- Give each stack a name, an icon and a colour
- Pick **any day** and choose what you're following — training days get the Sport stack, deadline weeks get Mind
- **Follow several stacks at once.** Foundation *and* Sport on a lifting day; add Mind on top when the week demands it
- Set your *usual* combination, used automatically on days you haven't chosen
- Days you've already logged keep their history when you change what you follow next

### Several stacks, no double-dosing

When two stacks both call for creatine in the morning, you take it **once** — so Sana lists it once. Shared compounds are merged into a single dose that satisfies every stack asking for it, and marked `shared`. Coloured dots show which stacks each dose belongs to.

Each stack you're following gets its own card with a progress bar, so you can see at a glance that Foundation is done but Sport still has two doses left. Tap a card to **show only that stack's doses**; tap it again for the full list.

### Tick off a whole stack in one tap

- **Take all** on any stack card — the entire regimen, done in one tap
- **Take all** on any time group — the whole morning routine at once
- Both toggle: tap again to clear, if you tapped by mistake

Ticking a shared dose credits every stack that calls for it, so the counters always agree.

### A dose checklist, grouped by time

Doses are sorted into **Morning · Midday · Evening · Night · Anytime**. One compound can appear in more than one slot — magnesium at night, creatine in the morning, beta-alanine split across the day — and each slot is its own checkbox.

The dial at the top counts the whole day, across every stack you're following, and turns green when it's all done.

### Know what you're taking

Tap the **ⓘ** beside any compound — or browse the **Library** tab — to read:

| | |
|---|---|
| **What it is** | Two or three lines, in plain language |
| **What it's taken for** | The benefits people take it for |
| **Common dose** | Typical adult ranges |
| **Usual timing** | Morning, night, with food, pre-workout |
| **Worth knowing** | Interactions, absorption, cautions |

**39 compounds** are included across seven categories — Foundational, Cognitive, Performance, Calm & Sleep, Longevity, Gut & Immunity, and Mood — covering the things most people actually take: vitamin D3, omega-3, magnesium glycinate, creatine, curcumin, ashwagandha, L-theanine, melatonin, berberine, NAC, lion's mane, and more. Search by name or by what you're after (*"jet lag"*, *"inflammation"*, *"focus"*).

Anything not in the library, you can add by hand — prescriptions, niche compounds, whatever you take.

### Weeks, months, and the long view

- **Week strip** — seven days at a glance, each showing doses taken against doses due
- **Month calendar** — every day shaded by how complete it was; tap any day to jump to it
- **26-week heatmap** — the long arc of your consistency
- **Streaks** — current run, best run, and a rolling 30-day adherence rate
- **By compound** — which specific things you actually remember, and which you don't

### Yours, and only yours

No account, no server, no tracking. Everything is stored in your own browser's local storage and never leaves your device.

- **Export** a full `.json` backup, or your log as `.csv` for a spreadsheet
- **Import** a backup to restore, or to move to another browser or device
- **Erase** everything from Settings

Because data is stored per-browser, clearing your browser's site data will wipe your history — so **export a backup now and then** if it matters to you.

---

## Run your own copy (GitHub Pages)

Sana is one self-contained HTML file. No build step, no tooling, nothing to install.

1. Create a new GitHub repository named **`sana`**.
2. On the repo page, choose **Add file → Upload files** and upload **`index.html`** (and optionally `README.md`, `banner.svg`, and `LICENSE`).
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose the **`main`** branch and the **`/ (root)`** folder, and press **Save**.
4. Wait a minute, then open **`https://<your-username>.github.io/sana/`**.

That's it — your instance is live.

> Prefer a different repo name? Whatever you call it becomes the last part of the URL.

You can also just **download `index.html` and double-click it** — it runs straight off your hard drive, offline, exactly the same.

### Add it to your phone

Open your Pages URL in Safari or Chrome on your phone and choose **Add to Home Screen**. It opens full-screen like an app, and works with no connection.

---

## Under the hood

One file. Plain HTML, CSS and JavaScript — no frameworks, no libraries, no CDN calls except Google Fonts.

| | |
|---|---|
| **Persistence** | `localStorage`, with a single `migrate()` pass normalising every state that comes in — local, imported, or seeded |
| **Dose merging** | A day resolves to a set of stacks, flattened into *units* keyed by compound + time slot; a unit holds every underlying entry, so one tick satisfies all of them |
| **Graphics** | Hand-drawn inline SVG: the dose dial, every capsule, tablet, softgel and powder scoop |
| **Interaction** | One delegated click listener over `data-act` attributes, so no control can be orphaned by a re-render |
| **Typography** | Fraunces (display), Instrument Sans (body), Spline Sans Mono (figures) |
| **Accessibility** | Keyboard focus rings, 44px touch targets, `prefers-reduced-motion` respected |

Works in any modern browser, on desktop and mobile.

---

## Disclaimer

Sana is a personal organisational tool and a general educational reference. It does not diagnose, treat, or prescribe, and the information it shows is drawn from general public sources — it is not tailored to you.

Doses shown are common adult ranges, not recommendations. Supplements can interact with medications and with each other, and "natural" does not mean "harmless". **Speak to a doctor or pharmacist** before starting, stopping, or combining anything — and especially if you are pregnant, nursing, taking prescription medication, or managing a health condition.

---

## License

Released under the **MIT License** — see [`LICENSE`](LICENSE). Use it, fork it, make it yours.
