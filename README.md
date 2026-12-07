# bSI certifikace – front page redesign

Pitch demo by Alture: the bsicertifikace.cz front page (Bim.Point's buildingSMART certification courses) rebuilt as a
fast, animated Astro site with no CMS (the live site is WordPress/Elementor). Czech only, one page; Registrace and
Přihlášení point to the live site. Sister demo: `jmalture/di5-tech` (di5-tech.cz, same company, same architecture).

- Repo: https://github.com/jmalture/bsi_certifikace, branch `main`, local `C:\Data\Work\Alture\Clients\bsi\bsi_certifikace`
- Preview (Hostinger temporary domain): https://darkorchid-flamingo-684507.hostingersite.com/
- Pitched with the `astro-sales-email` skill; reusable parts are catalogued in the `astro-component-library` skill
  (`references/bim-point.md`).

![Fold, 1440](docs/shots/fold-1440.jpg)

## Stack

- Astro 7, `output: 'static'` + `@astrojs/node` standalone (Hostinger runs `dist/server/entry.mjs`), sitemap.
- CSS inlined into every page (`build.inlineStylesheets: 'always'`), `trailingSlash: 'always'`, directory format.
- Self-hosted Open Sans variable (`public/fonts`), the client's only font.
- No framework, no 3D library: vanilla TypeScript, one inline SVG scene, a 2D canvas for the ribbon.
- Same architecture as BLL_website, sdx-website, jenomics-website and di5-tech (see the `astro-marketing-site` skill).

## Run, build, deploy

```bash
npm install --include=dev   # npm omit=dev is set globally on Honza's PC
npm run dev                 # http://localhost:4321
npm run build               # must pass before every push
npm start                   # serves dist/ like Hostinger (HOST / PORT env)
npm run format              # prettier (astro plugin); npm run check:format only checks
```

Astro 7 needs Node >= 22.23.4.

**Hostinger** (Node.js web app): framework Astro, build `npm run build`, output `dist`, entry `server/entry.mjs`,
Node 22. Do not switch to `output: 'server'`. The preview is built from `main`, so push only presentable states and
never force-push. `SITE_URL` env sets the canonical domain.

## Structure

```
src/
  pages/index.astro          route: passes lang="cs" to the template
  templates/Home.astro       Base layout + the section list
  layouts/Base.astro         <head>, meta/OG, JSON-LD (EducationalOrganization), font preload, Header, Footer, site.ts
  components/
    home/index.astro         section order
    home/01-hero.astro ... 07-kontakt.astro   one file per section (markup, <style is:global>, small <script>)
    Header.astro, Footer.astro
    ui/Ribbon.astro          canvas remake of the site's "vlny-1" wave ribbon (signature background)
    ui/Bubbles.astro         soft blob bubbles that morph, drift and move with scroll
    ui/Rise.astro            rising soap bubbles + sonar rings: tried and removed on request, not used
    ui/Icon.astro, Logo.astro, logo.svg.html (Bim.Point logo)
  i18n/chrome.json, home.json  all texts ({ cs: {...} }), read with pick()
  i18n/index.ts              LANGS, pick(), URLS (live-site links), FIRM (coordinator, mail, phone, address)
  scripts/site.ts            shared behaviour (see below)
  styles/site.css            tokens, base, buttons, reveal, lines, lit words, progress bar, reduced motion
public/media/                lecturer portraits (338 px + @2x 676 px webp, upscaled 4x with Magnific), og.png
docs/BRAND.md, STATUS.md     brand facts, feedback rounds, open items
docs/shots/                  screenshots (1440 and 390 folds, sections)
```

## Sections (front page, top to bottom)

| # | File | What it shows | Motion |
| --- | --- | --- | --- |
| Header | `Header.astro` | Bim.Point logo, 5 anchor links + Přihlášení, navy "Registrace" pill; burger drawer on phones | Solid after scrolling, hides on scroll down and returns on scroll up, active section underlined (`aria-current`); drawer locks scroll, Esc closes; no `backdrop-filter`/transform on the open header (it clipped the mobile menu). |
| 01 | `home/01-hero.astro` | Light sky hero: kicker "Profesionální certifikace", H1 "buildingSMART" in a blue-to-navy gradient, lead, "Registrace" button and a "Nové termíny školení" badge; right: isometric stack of four BIM layer slabs with chips IFC / openBIM / bSI | Slabs "explode" apart and settle back in a 7 s loop (staggered per slab), nodes blip, a dashed axis runs, chips bob; badge dot pings; two big morphing blobs; live canvas Ribbon behind (drawn 2.6x wider on phones so its middle shows). All pause off screen. |
| 02 | `home/02-credentials.astro` | Navy strip overlapping the hero's bottom: czBIM buildingSMART CZ, EU BIM Task Group, IFMA, buildingSMART International | Items reveal one after another. |
| 03 | `home/03-why.astro` | "Proč s námi?": lead paragraph + button left, five numbered cards right | Lead words light up one by one as you scroll (CSS `animation-timeline: view()`, JS fallback); cards slide in from the right; two Bubbles. |
| 04 | `home/04-lektori.astro` | Dark "Naši lektoři": four round portraits, first name / last name (blue), role, LinkedIn | Staggered reveal; portraits are blob-shaped (alternating two shapes) and on hover (mouse only) round into a circle, lift 6 px, the photo zooms 6 % and loses its slight greyscale; horizontal swipe row with scroll-snap below 760 px; Ribbon (flipped, light blue) + navy Bubbles behind. |
| 05 | `home/05-certifikace.astro` | "Certifikace": two-column intro, four check cards (what you learn), dark "Cesta k certifikátu" journey band (1 Školení → 2 Zkouška → Certifikát bSI), then two cards "Náš přístup" (with count-up stats 1 day, 5 blocks) and "Závěrečná zkouška" (navy) | Check cards pop in; journey plays once when 45 % visible: orbs pop in sequence, the connecting line draws (2.1 s), labels rise, the final orb glows with two ripple rings and a light streak travels along the line on a loop; stats count up. |
| 06 | `home/06-akce.astro` | Blue-to-navy band: giant "20 %" student discount, heading, text, white mail button | Number counts up, morphing blob, Ribbon + Bubbles. |
| 07 | `home/07-kontakt.astro` | "Nevíte si rady?": text left, coordinator card right (portrait, name, mail and phone each with a copy button) | Card pops in; copy buttons show "Zkopírováno" (live region). |
| Footer | `Footer.astro` | Address, contacts, social icons | Static. |

### Signature pieces

- **Ribbon (`ui/Ribbon.astro`)**: about 38 hair-thin lines fan out from one wave curve with a tall folding arch,
  fading downwards: a live remake of the site's `vlny-1.svg`. The arch drifts and breathes, a ripple travels along
  the lines, each line trails the previous a little (the silky fold). Props: `rgb` ("r,g,b"), `flip`
  (`x` / `y` / `xy`), `seed` (time offset), `class`. Pauses off screen, one still frame under reduced motion.
- **Isometric BIM stack (hero SVG)**: four slabs (top face, left/right faces, grid pattern overlay) generated from a
  small array in the frontmatter; pure CSS animation (`bs-explode`, `bs-blip`, `bs-dash`, `bs-bob`). Cheap, no JS.
- **Bubbles (`ui/Bubbles.astro`)**: the site's soft squircle "Bublina" shape at low opacity, 44 s morph/drift loop,
  each bubble moves at its own speed with scroll. Props: `items` (`s` size px, `x`/`y` %, `d` delay, `tone`
  `blue`/`sky`/`navy`).
- **Journey band**: a three-step "path to the certificate" that plays once, a good pattern for any
  course → exam → certificate (or order → install → handover) story.

![Journey](docs/shots/journey.jpg)

More shots: `docs/shots/` (`fold-390.jpg`, `credentials.jpg`, `why-lit-words.jpg`, `lecturers.jpg`,
`path-cards.jpg`, `discount.jpg`, `contact-card.jpg`).

## Shared behaviour (`src/scripts/site.ts`)

Same file as di5-tech: `[data-reveal]` (up, `left`, `right`, `fade`, `pop`, stagger `--i`) and `.bs-lines` line-mask
headings, header (scrolled / hidden / drawer / active link), `[data-live]` pause off screen (+ `bs:visibility` event
for canvases), `[data-count]` count-up, `[data-copy]` copy buttons, scroll-lit words fallback. In CSS: scroll progress
bar, cross-document View Transitions, a full `prefers-reduced-motion` block. Without JS everything is visible.

## Brand tokens (`src/styles/site.css`, prefix `bs-`)

| Token | Value | Use |
| --- | --- | --- |
| `--bs-navy` | `#001E47` | primary: headlines, dark sections, main button |
| `--bs-navy-d` / `--bs-navy-2` | `#00122B` / `#06295C` | deepest navy (gradients, footer) / layered dark surfaces |
| `--bs-blue` | `#009CDD` | brand blue: accents, ribbon lines, chips |
| `--bs-blue-d` | `#0079B0` | blue darkened so white text reaches 4.5:1 |
| `--bs-blue-l` | `#52C8F8` | blue on navy (last names, final step) |
| `--bs-sky` / `--bs-sky-2` / `--bs-mist` | `#C8EFFF` / `#E6F7FF` / `#F3F9FD` | light blob surfaces, hero and section backgrounds |
| `--bs-ink` / `--bs-grey` / `--bs-line` | `#0B1B33` / `#4F607A` / `#D5E6F1` | text, secondary text, borders |

Type: Open Sans only, headings 800 with tight negative tracking (H1 up to 5.9 rem), letter-spaced 700 kickers with a
blue pill. Shape: soft blob / squircle (`--bs-blob`, `--bs-blob-2` border-radius shapes), radius 28 / 44 px, sections
overlap with rounded top corners. Motion: `--bs-ease cubic-bezier(.2,.7,.2,1)`, 220 / 560 / 1000 ms, calm, no bounce.

## How to reuse (another course provider, certification body, association, B2B training)

Swap:
1. **Tokens** in `site.css` `:root` and the font; rename the `bs-` prefix for a new client.
2. **Texts**: `src/i18n/home.json`, `chrome.json`; links and contact in `URLS` / `FIRM` (`src/i18n/index.ts`).
3. **Hero scene**: change the `slabs` array (colours per face, count, spacing) and the three chips to the client's
   topic; or replace the SVG with another isometric object but keep the explode/settle loop idea.
4. **Ribbon**: recolour with `rgb`; it suits brands with wave or line motifs. Drop it for brands without one.
5. **Credentials strip**: memberships, accreditations, partners (4 items fill the row).
6. **Lecturers**: portraits 3:4 at 338 + 676 px webp (`public/media/<slug>.webp` + `@2x`); upscale small originals
   (Magnific `ultra-sublime` worked here) and ask for real originals.
7. **Journey**: three step labels; the final step gets the check and ripples.
8. **Discount band** (`06-akce.astro`): any single number offer; **contact card**: one named person with copy buttons.
9. `astro.config.mjs` `site`, `Base.astro` JSON-LD (EducationalOrganization) and meta, `og.png`, `favicon.svg`.

Fits: training and certification providers, professional associations, course and exam organisers, small B2B
consultancies with named experts. Lighter and friendlier than di5-tech (which suits software / data pitches).

## Open items

- Portraits on the live site are only 169 x 226 px (upscaled here): request originals.
- Dated course terms are not in the live front page HTML (the badge links to /registrace/).
- New copy waiting for client approval: `docs/STATUS.md`.
