# Notes for Claude in this repo

This fork also carries project skills for building the revenue sites (Astro + Cloudflare):

- `design-taste-frontend` (taste-skill): use on every site page you design or restyle.
- `gsap-*` (official GSAP skills): use for animation, mainly on the photography brand. Keep
  animation light on the tools and digital-products sites, which depend on search traffic.
- ThreeUI (a Three.js React library, not a skill): only for one hero or showpiece section on the
  photography brand, loaded as a `client:visible` island with a still fallback.

taste-skill is a git submodule; run `git submodule update --init` if
`.claude/skills/design-taste-frontend` is empty. Details, setup and how the three fit together:
[docs/web-building-aids.md](docs/web-building-aids.md). Licences and upstream commits:
[.claude/skills/THIRD_PARTY_NOTICES.md](.claude/skills/THIRD_PARTY_NOTICES.md).
