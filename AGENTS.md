# AI Web Experience Collection — Agent Guide

Read the work’s DESIGN, acceptance, architecture and source notes under `docs/<work>/` (entrance: `docs/collection/DESIGN.md`). Preserve individual identities, attribution and delivery provenance. Keep independent Vite documents and runtimes. Use `%BASE_URL%` in HTML and `import.meta.env.BASE_URL` at runtime.

- One Lenis clock per smoothed work. Keep native touch and dialog scrolling, immediate restoration and no secondary easing. Never trap scrolling on non-overflowing elements. Reduced motion disables smoothing and transitions.
- For narrative handoffs use `experiences/shared/soft-swap.ts`, opacity fades and index dead bands. Allow ≥25% viewport for scrubbed fades or ≥450 ms for timed reveals.
- F1: read `docs/f1/SCROLL-AUDIT.md`. Keep Enter → Living Hold → Exit in normal flow without overlap, masks or spacer patches. Keep Lenis lerp 0.105 and Canvas only (1.5 DPR, 3M pixels), teardown and dev-only inspection. Remeasure before refreshing after input settles.
- VERDANT text groups own spacing. FUSION/ORBITAL start silent. Preserve visibility suspension, keyboard access and still/reading fallbacks.

## On-demand workflows
- Keep one root lockfile. For project-path browser checks see `docs/collection/BROWSER-CHECKS.md`. Never run `scripts/prepare-data.mjs` or `scripts/prepare-assets.mjs` as verification. Never commit `dist/`, caches, screenshots, or ZIPs.
- **Adding a supplied website ZIP**: load `.agents/skills/collection-add-work/SKILL.md`.
- **Multi-viewport QA, clock/font inventory & Pages release**: load `.agents/skills/collection-qa-release/SKILL.md`.
- **Delivery**: branch → PR → self-review → checks pass → merge → verify Pages deployment → `0/0` sync; pushes, merges, dependency updates, and deployments require explicit task authorization.
