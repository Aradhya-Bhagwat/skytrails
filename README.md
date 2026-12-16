<div align="center">

<img src="assets/logo.png" alt="SkyTrails logo" width="120">

<h1>SkyTrails</h1>

<p><strong>A tablet-first birding companion for iPad and iPhone.</strong></p>
<p>Discover nearby birds, follow migration, build watchlists, and identify wildlife in the field.</p>

<a href="https://skytrails-chi.vercel.app/" target="_blank">
  <img src="https://img.shields.io/badge/Visit-SkyTrails-00A884?style=for-the-badge&logo=vercel&logoColor=white" alt="Visit SkyTrails">
</a>

</div>

## About

SkyTrails helps birders discover nearby birds and hotspots, understand migration activity, build watchlists, record sightings, and use guided identification tools to turn field observations into confident matches.

Built by a student team at MIT World Peace University, Pune, SkyTrails is currently available in iOS beta while Android development continues.

## Features

- **Home dashboard** — Explore migration forecasts, nearby species, birding hotspots, and birding news.
- **Watchlists** — Track species to discover, observed birds, locations, dates, notes, and photographs.
- **Guided identification** — Use size, shape, location, date, and field marks to rank likely species.
- **Responsive experience** — Designed primarily for tablets and optimized for iPhone and Android phones.
- **Dark mode** — Automatically follows system preferences with a manual theme toggle.
- **Privacy and account controls** — Includes clear privacy, support, and account deletion information.

## Website

The SkyTrails marketing website is a lightweight static site built with HTML, CSS, and vanilla JavaScript. It includes:

- Main website
- Privacy policy
- Support center
- Responsive navigation
- Light and dark themes
- Interactive identification previews

## Project structure

```text
.
├── assets/
│   ├── Home.png
│   ├── Identify-1.png
│   ├── Identify-2.png
│   ├── Identify-3.png
│   ├── Watchlist.png
│   └── logo.png
├── index.html
├── privacy.html
├── support.html
├── script.js
├── styles.css
└── README.md
```

## Local development

No build step or package installation is required.

From the repository root, start a local HTTP server:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deployment

The website can be deployed directly to Vercel or any static hosting provider:

1. Import this repository into Vercel.
2. Use the repository root as the project directory.
3. Leave the build command empty.
4. Use the default output behavior for static files.
5. Optionally configure `support.html` and `privacy.html` as `/support` and `/privacy` routes.

The current site does not require environment variables or server-side configuration.

## Beta

The iOS beta is available through TestFlight. Beta access requests can be sent to:

**skytrails.dev@gmail.com**

For support, account deletion requests, or bug reports, use the [Support page](support.html) or email the contact above.

## Development team

- [Aradhya Bhagwat](mailto:aradhyabhagwat@mitwpu.edu.in) — iOS Developer
- [Disha Jain](mailto:disha.jain@mitwpu.edu.in) — iOS Developer
- [Tanmay Dani](mailto:tanmay.dani@mitwpu.edu.in) — iOS Developer
- Soumyadeep Guria — iOS Developer and Beta Support

## Privacy

SkyTrails describes its data collection, storage, third-party services, and account deletion process in the [Privacy Policy](privacy.html).

## License

License information has not been specified for this project. All rights remain with the project team unless an open-source license is added.

Please give a ⭐ if you liked it
