# Reaz Romen — ten creative visual directions

Scope: independent DEV homepage alternatives, not a production migration. Existing portfolio, writing, About, FINGEEN links and the Classic/Interactive editions are retained. No new runtime framework, backend, server or animation dependency. Real project screenshots are reused; conceptual diagrams are not live telemetry.

## Creative skill registry
Existing Anthropic frontend-design and official GreenSock skills remain in `.agents/skills`. The six additional design references under `design/creative-skills/` are pinned snapshots with upstream source and license: Taste, Impeccable, Awwwards Web Design, Awwwards UI, Top Design, UI/UX Pro Max. Vercel Web Interface Guidelines: https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines (reviewed as reference; not vendored because repository-level license was not confirmed). These are curated guidance snapshots, not full upstream package installations; external lifecycle hooks, launchers and dependency trees are not executed. Original user constraints override conflicting suggestions for new effects or framework changes.

Applied principles: one visual thesis per direction, independent composition, meaningful type hierarchy, material-aware palette, real content, semantic links, responsive layouts, visible keyboard focus, reduced-motion preference, no fake metrics. Review all options before selecting one. The Impeccable selection workflow is adapted to the user's explicit request for ten deployed alternatives, not a single selected world.

## Design directions
01 Switchboard Manual — Bell System-era documentation and signal paths; retro engineering credibility.
02 Swiss Signal — strong modernist typography, RR monogram, cobalt and white.
03 Architecture Atlas — technical blueprint and interconnected systems.
04 Field Notes — research notebook, annotated evidence and human editorial texture.
05 Foundry — industrial dark materials, copper and engineering work imagery.
06 Signal Journal — science publication, waveform and serif typography.
07 Constructivist Poster — high-contrast graphic identity and geometric signature.
08 Orbital Observatory — cosmology-inspired systems thinking, restrained orbital illustration.
09 Object Gallery — museum-like curation of actual engineering work.
10 Modular Laboratory — maker-workshop and FINGEEN, asymmetric modules.

## Build and release
`python3 design/generate-creative-directions.py` regenerates ten static pages and the gallery from shared factual content. CSS is tracked at `designs/designs.css`; browser screenshots in `designs/thumbs/` are independently captured from each rendered desktop homepage. Static gallery routes: `/designs/`, `/designs/<slug>/`. The DEV root is mapped to the gallery during review, with `/interactive/` and `/classic.html` unchanged. Production is not touched. Browser checks use 1440, 390 and 320px: HTTP, rendered theme, image loading, navigation presence, no horizontal overflow, no JS page errors; visual contact sheet reviewed separately. This is not a full WCAG or Lighthouse audit. No final theme selection yet.
