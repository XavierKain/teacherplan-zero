# TeacherPlan Zero

> Lesson plans in minutes — no subscription, no login, no nonsense.

A static HTML lesson planning app for K–10 teachers. Buy once ($5), use forever, works 100% offline.

---

## Features

- **Drag-and-drop builder** — Introduction, Activity, Discussion, Assessment, Homework blocks
- **4 ready-made templates** — Math, Reading/ELA, Science, History
- **Weekly calendar view** — drag saved lessons onto Mon–Fri
- **One-click PDF export** — print-ready lesson plans
- **Local saves** — all data in localStorage, no cloud needed
- **Live time tracker** — shows planned vs. target duration
- **100% offline** — open the file in any browser, no internet required
- **No account** — zero login, zero signup, zero nonsense

## Stack

- HTML + CSS (vanilla, no build step)
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- [SortableJS](https://sortablejs.github.io/Sortable/) for drag-and-drop
- [html2pdf.js](https://ekoopmans.github.io/html2pdf.js/) for PDF export
- `localStorage` for persistence

## Files

| File | Description |
|------|-------------|
| `index.html` | The main app — lesson planner |
| `landing.html` | Marketing landing page |
| `README.md` | You're here |

## Getting Started

Just open `index.html` in any modern browser. That's it.

```bash
# If you want to run it locally with a dev server:
npx serve .

# Or just double-click index.html
```

## Usage

1. **Fill in lesson info** — title, subject, grade, duration, objectives
2. **Add blocks** — drag in Introduction, Activity, Discussion, Assessment, Homework blocks
3. **Or load a template** — Math, Reading, Science, History templates ready to go
4. **Adjust & reorder** — drag blocks, edit durations and notes
5. **Save** — stored locally in your browser
6. **Export PDF** — beautiful print-ready document in one click
7. **Week view** — plan your whole week with the calendar

## Design System

Built with a Claymorphism design style:
- **Primary:** `#6C63FF` (indigo)
- **Accent:** `#FFD166` (yellow)
- **Font:** Nunito (friendly, accessible)
- Thick borders, soft shadows, rounded corners
- WCAG AA compliant contrast ratios

## License

MIT — use freely, modify, sell your own version.

---

*Made for teachers who have better things to do than manage software subscriptions.*
