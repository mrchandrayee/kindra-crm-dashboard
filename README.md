# Kindra — Holls & Vine Interiors CRM Dashboard

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/kindra-crm-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive vanilla HTML/CSS/JavaScript recreation based on the supplied 5.3-second screen recording.

## Run
1. Extract `kindra-crm-dashboard.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.

No npm install, build tools or server are required.

Optional local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## What is visible in the video

The video title reads **CRM dashboard**. The app brand is **Kindra**, with workspace label **Holls & Vine Interiors**. The UI uses a dark, warm brown glass style with ivory text and muted gold accents. The visible welcome is **Welcome back, Mira**.

### Overview
- Studio balance: $47,642.67
- Cash flow: $107,648.59 money in; $49,054.38 money out; +$58,594.91 net
- Recent activity
- Studio goals: Q4 bookings, Showroom refit fund, New client referrals
- Cash-flow Week / Month / Year controls

### Pipeline
- Enquiry, Concept, Proposal and Contract columns
- Open commission counts and values
- Board / All deals / Forecast navigation
- Search/filter chips for Everyone, Mira, Jonah, Priya, Tomás and Aiko
- Sample commission cards with project, client, value, date and owner
- Add commission form
- Drag a commission card to another stage

### Schedule
- Week and Agenda views
- Nov 9 – Nov 14, 2026 calendar
- Team filters and booking count
- Sample site visits, calls, meetings, install and order events
- Book something form

### Growth
- Revenue / Sources / Team tabs
- Won this year: $271,716; average commission: $11,581; days to sign: 26; best month: Oct
- Monthly won-value bar chart
- 81% win rate; 22 won, 5 lost, 20 still open

### Clients, Finance and Projects
- Client directory with status filters and add-client form
- Finance metrics, revenue chart, recent invoices and create-invoice demo
- Project cards and search, create project and CSV export

Also includes sidebar navigation, quick add, collapse sidebar, appearance toggle, keyboard search (Ctrl/⌘ + K), modals and toast feedback.

## Source code visible in the video

The bottom code editor is labelled `src/motion.ts`. The readable code fragment is:

```ts
export function slidePill(pill, target, { radius = 13 } = {}) {
  const to: Edges = {
    l: target.offsetLeft,
    t: target.offsetTop,
    r: W - target.offsetLeft - target.offsetWidth,
    b: H - target.offsetTop - target.offsetHeight
  };
  const clip = (e: Edges) =>
    `inset(${e.t}px ${e.r}px ${e.b}px ${e.l}px round ${radius}px)`;
  const st = host.__st ?? { ...prev };
  const fwd = to.l > prev.l;
  // the leading edge runs ahead, the trailing edge catches up
  const [lead, trail] = fwd ? ['r', 'l'] : ['l', 'r'];
  const paint = () => gsap.set(pill, { clipPath: clip(st) });
  gsap.to(st, { [lead]: to[lead], duration: 0.36,
    ease: 'power3.out', onUpdate: paint });
  gsap.to(st, { [trail]: to[trail], duration: 0.55,
    ease: 'power3.inOut', onUpdate: paint });
}
```

This small animation helper is the only source excerpt clearly visible in the recording. The full original React/TypeScript project is not shown. The recreation implements the visual CRM and practical frontend interactions; it does not claim to recover unseen source files.

## Demo limitations
All CRM records, contacts, commission values, schedule events, financial figures and goals are local sample data transcribed/reconstructed from visible UI. Forms, drag/drop, theme, filters and CSV export work in the browser. There is no database, authentication, email, calendar sync, payment gateway, accounting integration or production CRM backend.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
