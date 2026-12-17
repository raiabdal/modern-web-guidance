# Web-building aids: design taste, GSAP and ThreeUI

Three outside tools for building the revenue sites (photography brand, image tools site, digital
products shop) on Astro + Cloudflare. Two are Claude Code skills that load automatically from
`.claude/skills/`; the third is a component library you install per site, only where it earns its
weight.

| Aid | What it is | Where it lives | Use on |
|---|---|---|---|
| taste-skill (`design-taste-frontend`) | Anti-generic design skill: copy, layout, photos, motion, plus a browser checker and finish gate | `vendor/taste-skill` (git submodule), linked into `.claude/skills/design-taste-frontend` | Every site |
| GSAP skills (`gsap-*`) | Official GreenSock skills for correct GSAP code: core, timeline, ScrollTrigger, plugins, utils, React, Vue/Svelte, performance | `.claude/skills/gsap-*` (copied) | Mainly the photography brand |
| ThreeUI | MIT Three.js / React component library by Meng To ([github.com/MengTo/threeui](https://github.com/MengTo/threeui)) | Not in this repo. `npm install @designcodeio/threeui` in a site that needs it | One showpiece section on the photography brand |

Attribution and licences: [`.claude/skills/THIRD_PARTY_NOTICES.md`](../.claude/skills/THIRD_PARTY_NOTICES.md).

## Setup

taste-skill is a submodule, so clone with it:

```bash
git clone --recurse-submodules https://github.com/raiabdal/modern-web-guidance
# or, in an existing clone:
git submodule update --init
```

Without this step the `design-taste-frontend` link points at an empty folder and the skill does not
load. taste-skill's scripts need Node 22+ and a Chrome, Edge or Chromium binary (ffmpeg optional).

To move taste-skill to a newer upstream release, read the upstream changelog first, then:

```bash
git -C vendor/taste-skill fetch && git -C vendor/taste-skill checkout <commit-or-tag>
git add vendor/taste-skill && git commit -m "Update taste-skill to <version>"
```

The GSAP skills are plain copies; refresh them by copying `skills/gsap-*/SKILL.md` from
[greensock/gsap-skills](https://github.com/greensock/gsap-skills) and updating the commit in
`THIRD_PARTY_NOTICES.md`.

## How to use each one

### taste-skill: every site

- It triggers on any landing page, redesign or "this looks generic" request. It is prescriptive:
  it decides the page plan by the kind of business, deals palettes and heroes by script, writes copy
  to rules, and runs a gate (`scripts/gate.mjs`) in headless Chrome before it calls a page done.
- While the skill is in use, its Stop hook checks the page before Claude finishes, but only once a
  build has been armed with `gate.mjs --start`. Without one it lets Claude stop (at most it says once
  how to arm the gate for a page it recognises).
- How our sites map onto its kinds:
  - **Photography brand**: `product` (prints, presets) or `service` (shoots, workshops). Photographs
    lead, which suits a photographer: your own photos replace its licensed stand-ins.
  - **Image tools site**: `software`. Show the real tool UI working on a real image.
  - **Digital products**: `product`.
- With Astro, point the gate at the built page: `--start dist/index.html --root dist`.

### GSAP: mostly the photography brand

- Good fits there: a hero entrance, a SplitText headline, Flip transitions between gallery and
  lightbox layouts, a pinned ScrollTrigger photo story on one long page.
- Tools and products sites: keep animation light. Prefer CSS transitions and the motion layer
  taste-skill already ships; add GSAP only for something CSS can't do. Heavy scroll scripts hurt
  Core Web Vitals, and these sites live on search traffic.
- Always wrap animation in `gsap.matchMedia()` with a `prefers-reduced-motion` branch
  (`gsap-core`). In Astro, run GSAP in a client `<script>` or a hydrated island, never during
  server render.
- taste-skill bans scroll-linked motion outside a dealt moment. When the two disagree, taste-skill's
  page rules win; use GSAP to build the moments it allows.

### ThreeUI: sparingly, one showpiece

- Use it for at most one hero or showpiece section on the photography brand (for example a 3D
  print or lens showcase), never on the tools or products sites.
- It is a React library (peer deps `react`, `react-dom`, `three`). In Astro, add the React
  integration and mount it as an island with `client:visible` so Three.js only loads when the
  section is on screen. Give it a still image fallback for reduced motion and weak devices.
- Some components load media from `threeui.com` or public CDNs. Copy what you need into the site's
  `public/` folder (see its README) so the page doesn't depend on someone else's server.
- Conflict to know about: taste-skill treats a photography site as non-tech and fails WebGL
  effects there unless the brief asks for a 3D render. If you add a ThreeUI hero, say so in the
  brief ("a 3D print showcase in the hero") or waive the finding in `.taste-skill/waivers.json`
  with that reason.
- Check licences per component: the Community code and its assets are MIT; fonts are OFL; media
  loaded from `threeui.com` is not covered by the MIT licence.
