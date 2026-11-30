# BuiltWithPurpose.dev

Source for [builtwithpurpose.dev](https://builtwithpurpose.dev), the professional portfolio of **Julius L. Moore**: U.S. Army veteran, licensed practical nurse, former GS-11 federal supervisor and WGU B.S. Information Technology student.

The site is an expanded version of my résumé. A recruiter who reads the two-page résumé can come here for the evidence behind it: project case studies, documented troubleshooting, and the full career history.

## Structure

```
.
├── index.html                 # Home: hero, projects, about, skills, troubleshooting, experience, education, contact
├── projects/                  # Case studies (problem → contribution → architecture → implementation →
│   ├── pdgm-lookup.html       #   challenges → validation → status → lessons learned)
│   ├── aria-chloe.html
│   ├── home-network.html
│   ├── mea.html               # Replaces the former architecture.html (301 redirect in _redirects)
│   ├── closet-monitor.html
│   ├── creators-lab.html
│   └── study-suite.html
├── lab-001.html               # Troubleshooting: devices offline after a bridge-mode cutover
├── lab-002.html               # Troubleshooting: Tailscale DNS takeover and host TCP failure
├── assets/css/site.css        # Shared design system (tokens, light/dark themes, components)
├── assets/js/site.js          # Theme toggle, mobile menu, scroll reveal
├── bg.webm / bg.mp4           # Ambient floating-sphere background (desktop); CSS orbs on mobile
└── _redirects                 # Netlify redirects for retired URLs
```

No framework and no build step: hand-written HTML and CSS with a small amount of vanilla JavaScript. Netlify deploys from `main`.

## Content rules

- **Implemented and planned are labeled separately.** Every project shows a status marker (Live, In service, Previously deployed, In progress) and lists planned work separately.
- **Workplace skills are separated from independent learning.**
- **No internal infrastructure details.** No internal or VPN IP addresses, hostnames, SSIDs, access URLs or credentials appear on the public site.
- **No sensitive personal or employer data.** No patient data, no trainee names, no home address or phone number.
- **The résumé and the site match.** When the résumé changes, update the experience section here too.

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Use a local server rather than opening the file directly: the pages use root-relative paths (`/assets/...`).

---

© 2026 Julius L. Moore
