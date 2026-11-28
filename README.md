# nordic-sys.com

The Nordic Sys studio homepage — plain static HTML/CSS, served by GitHub Pages
(branch `main`, root). No build step, no cookies, no analytics.

- `index.html` — studio page with the project cards
- `press.html` — press kit (`press/`, `img/`)
- `privacy.html` — privacy notice + impresszum (EN/HU)

Product sites live on their own subdomains (helsa.nordic-sys.com, ferd.nordic-sys.com).

DNS: the `nordic-sys.com` zone is managed **in Plesk only** (the Plesk DigitalOcean
extension overwrites the whole zone on DO). Apex A records → GitHub Pages
(185.199.108–111.153), `www` CNAME → `nordic-sys.github.io`.
