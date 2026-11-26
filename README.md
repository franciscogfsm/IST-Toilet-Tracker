<div align="center">

<img src="public/Imagem2.png" width="96" alt="IST Toilet Tracker logo">

# IST Toilet Tracker

**Every bathroom at Técnico, mapped and reviewed.**

Find the nearest bathroom on campus, see how clean it really is,<br>
and leave a review for the next person.

[![Stars](https://img.shields.io/github/stars/franciscogfsm/IST-Toilet-Tracker?style=flat&color=E3B341)](https://github.com/franciscogfsm/IST-Toilet-Tracker/stargazers)
[![Licence](https://img.shields.io/github/license/franciscogfsm/IST-Toilet-Tracker?style=flat&label=licence&color=A42E2B)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/franciscogfsm/IST-Toilet-Tracker?style=flat&label=updated&color=2EA043)](https://github.com/franciscogfsm/IST-Toilet-Tracker/commits)
[![Top language](https://img.shields.io/github/languages/top/franciscogfsm/IST-Toilet-Tracker?style=flat&color=0969DA)](https://github.com/franciscogfsm/IST-Toilet-Tracker)
[![Live](https://img.shields.io/badge/live-Vercel-000000?style=flat&logo=vercel&logoColor=white)](https://ist-toilet-tracker.vercel.app)

### [Open the map](https://ist-toilet-tracker.vercel.app)

<sub>Made for students at Instituto Superior Técnico · No account needed</sub>

<br>

<img src="docs/assets/banner.svg" width="820" alt="IST Toilet Tracker">

</div>

## How it works

| 1. Find | 2. Check | 3. Review |
| --- | --- | --- |
| Search by name, building or floor, or tap the map to see every bathroom around you. | Each pin is coloured Excellent, Good or Basic, with its accessibility and recent reviews. | Rate cleanliness and privacy and write a few words. A captcha keeps the reviews honest. |

## What you get

- **A campus map.** Every bathroom on a Leaflet map, with your position and a colour legend.
- **Filters.** By floor, by building, and accessible-only.
- **Real reviews.** Cleanliness and privacy ratings, shown live from Supabase.
- **Stats.** Campus-wide numbers and the most recent reviews.
- **Favourites.** Keep the ones you trust.

## Run it

```bash
npm install
npm run dev
```

The database schema and seed data are in [`supabase-schema.sql`](supabase-schema.sql) and
[`supabase-seed.sql`](supabase-seed.sql).

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run preview` | Serve the production build |
| `npm run lint` | Lint |

## Contributing

Know a bathroom that isn't on the map? Read [`CONTRIBUTING.md`](CONTRIBUTING.md); the code layout and
conventions are in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

## Built with

React · TypeScript · Vite · Tailwind CSS · Leaflet · TanStack Query · Supabase

## Licence

[MIT](LICENSE) © Francisco Martins
