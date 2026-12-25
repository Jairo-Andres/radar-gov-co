# Radar .gov.co

[![CI](https://github.com/Jairo-Andres/radar-gov-co/actions/workflows/ci.yml/badge.svg)](https://github.com/Jairo-Andres/radar-gov-co/actions/workflows/ci.yml)

[Versión en español](README.md)

Weekly, automated quality audit of 61 Colombian government websites: accessibility (WCAG 2.1 AA), mobile, performance, best practices, SEO and failed resources. Results are stored as dated JSON and published as a [ranking website](https://radar-gov-co.vercel.app/?lang=en).

![Radar home page: average score of 72, 11 of 61 sites rated good, and a 3D radar with one beacon per website](docs/img/radar.webp)

## Latest findings

Measured on December 21, 2026. Of the 61 websites, 46 could be measured; the rest did not respond or do not allow the visit.

- **42 of 46** fail at least one WCAG 2.1 A or AA rule, and 27 fail at least one with critical impact.
- 30 have text with insufficient contrast and 28 have links with no accessible name.
- 11 overflow horizontally on a phone.

## Overall score: components and weights (methodology version 2)

| Component | Weight | How it is computed |
|---|---|---|
| **Accessibility** | **35%** | 50% axe-core (WCAG 2.1 A and AA) + 50% Lighthouse accessibility (mobile/desktop average) |
| **Mobile** | 20% | Lighthouse mobile performance (median of 3) **minus** 0.5 points per pixel of horizontal overflow at 390 px (capped at 50) |
| **Performance** | 15% | Lighthouse desktop performance (median of 3) |
| **Best practices** | 10% | Lighthouse, average of the mobile and desktop medians |
| **SEO** | 10% | Lighthouse, average of the mobile and desktop medians |
| **Failed resources** | 10% | 100 minus 10 per first-party resource that fails while loading the visited pages |

Accessibility carries the most weight. Mobile performance only feeds "Mobile" and desktop performance only feeds "Performance", so the same measurement is never counted twice. The overall score is the weighted average of the available components (none if more than half of the weight is missing). Traffic light: green ≥ 80, yellow 50–79, red < 50. Ties share a position.

## Measurement details

- **axe-core:** each page starts at 100 and loses points once per failed rule by impact (critical 10, serious 6, moderate 3, minor 1). Each site reports `wcag_rules` (distinct WCAG rules failed) and, separately, `wcag_cases` (total affected elements, taking the larger of the desktop and mobile views of the same page instead of adding both).
- **Mobile:** 390 × 844 px viewport. Overflow is `scrollWidth − screen width`, penalized gradually from the first pixel with no tolerance.
- **Lighthouse:** 3 runs per view (mobile and desktop) on the homepage; the median of each category and metric is published, and the listed failed audits come from the median run. Mobile uses Lighthouse's default simulated throttling (slow 4G, 4x CPU); desktop uses the `desktop` preset.
- **Where it is measured from (separate series):** performance depends on the network of origin, so each location is its own series (`data/local-co/`, `data/github-actions/`). The official series is set in `sites.yaml` (`official_origin: github-actions`) because it runs in the cloud every week. Series are never mixed, and the weekly trend only compares runs within one series.
- **Mobile overflow:** it is read twice, 3 s apart, keeping the lower value. Evidence screenshots and the elements that widen the page are stored. `python -m radar recheck` re-checks an anomaly with a single visit, and a re-check can only lower a penalty.
- **Failed resources:** failures **while loading the 3 visited pages only**. Only HTTP errors (404, 500…) are penalized. Possible blocking (401/403/429) and network errors (reset connections, DNS, timeouts, ORB) are published in `failed_resources_unverified` but not penalized.
- **Third-party rule:** only the entity's own domain and subdomains count. For a site at the root of a shared suffix (`www.gov.co`), only that host counts, not other `.gov.co` entities.

## Ethical and legal limits (Colombian Law 1273 of 2009)

The Radar behaves like a regular visitor:

- At most 3 distinct pages per site, enforced in code.
- A pause of at least 3 seconds before every load, with everything run sequentially.
- One run per week.
- `robots.txt` is respected: a site is skipped when robots.txt disallows the homepage or cannot be read.
- An identifiable User-Agent.
- No load testing, vulnerability scanning, logins or form submissions.
- Security-related findings found by chance are never published: they go to the git-ignored `private/` folder.

Per site and week, that adds up to 11 page loads in about 3 minutes.

## Audited and excluded sites

The 61 sites are listed in `sites.yaml`: the presidency and state portals, 17 ministries, 17 national agencies, 4 oversight bodies, 8 governor's offices and 12 capital-city mayor's offices. The first 30 were verified on 2026-10-04 (41 of 44 candidates responded and allowed the visit); 31 more were added on 2026-12-13 (31 of 35 candidates passed). With 61 sites the weekly run takes about 3 hours, within the workflow's 330-minute limit. In December, the Tolima and Meta governor's offices, the Cúcuta mayor's office and the Judicial Branch were left out (robots.txt disallows the visit, no response, DNS failure, HTTP 504). In October three were excluded:

- **MinTIC:** robots.txt returns 403.
- **MinIgualdad:** the domain is down and does not resolve in DNS.
- **SIC:** robots.txt disallows the homepage.

## How to run it

Requirements: Python 3.12, Node 20+ and Google Chrome. See the commands in the Spanish section above: `verify`, `run [--only ids] [--measured-from ...]`, `history` and `pytest`.

## Deployment

- **Weekly run:** the GitHub Actions workflow runs the tests, audits every Monday at 6:00 a.m. Colombia time and commits `data/`. It can also be triggered manually.
- **CI:** `ci.yml` runs the auditor tests and the website tests (Playwright plus an axe-core scan of the website itself, which must report 0 WCAG violations) on every push.

## Ranking website ("The radar")

A static page in `web/` (plain HTML, CSS and JavaScript) reads `data/latest.json`, that day's `summary.json`, `history.json` and each site's detail file. It has three parts:

- **Animated radar:** distance to the center depends on the score and the sector on the type of entity. The animation is disabled with `prefers-reduced-motion`.
- **Leaderboard:** with a filter by type of entity.
- **Site sheet:** screenshots, score components, WCAG rules in plain language, LCP, mobile overflow and weekly trend. It can be deep-linked with `#id`.
- **Findings and "why it matters":** weekly headline numbers computed in `summary.json`, plus the legal basis (MinTIC Resolution 1519 of 2020 requires WCAG 2.1 AA since January 1, 2022).
- **Spanish and English:** ES/EN toggle, `?lang=en` links and browser-language default.
- **Light and dark theme:** sun/moon toggle saved in `localStorage`; the 3D radar screen stays dark in both.
- **Charts:** average-score gauge, one square per site, failure donut, rings on findings, weekly trend, heatmap leaderboard and stacked weights bar.
- **Share preview:** `og-image.png` is generated by `python -m radar og` and refreshed by the weekly workflow.
- **Shared "Rutas + Cota" identity:** the Radar is **line Q**. `tokens.css`, `components.css`, the monogram and the favicons are unmodified copies of the shared design system. Statuses always combine shape, text and color: good is a circle, fair a triangle and poor a square.

**Deploying to Vercel (Hobby plan):** import the repository, keep the root directory and deploy. `vercel.json` copies `web/` and `data/` into `dist/` without installing dependencies, so every push to `main`, including the weekly data commits, publishes a new version.

## Troubleshooting

- **The workflow didn't run:** GitHub disables scheduled workflows after 60 days without repository activity.
- **Many `sin_respuesta` (no response) sites in CI:** some .gov.co domains block data-center IPs. Run it locally and commit `data/`.
- **Lighthouse failures:** check that Chrome is installed, or set `RADAR_CHROME_PATH`.
- **`omitido_robots`:** robots.txt disallows the visit; it is respected, never bypassed.

## License

Code under the [MIT](LICENSE) license. Screenshots show third-party websites and are published only as evidence of each measurement. This is an academic project, not affiliated with the audited entities.

---

Built by [Jairo Sierra](https://www.linkedin.com/in/jairo-andres31-analyst) · part of his [portfolio](https://portafolio-jairo-sierra.vercel.app/?lang=en)
