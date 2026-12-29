# Interactive Identity — UI design protocol

Scope: reazromen.com, Interactive Edition. Production Classic Edition is unchanged.

## Primary design skill
Anthropic Frontend Design, upstream commit 719bc4d770751e89b8937629f83a2f87bcdef070.
Source: https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070/skills/frontend-design
The original skill and Apache 2.0 license are stored under .agents/skills/frontend-design/.

Supporting guidance:
- UI/UX Pro Max (MIT): https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Taste Skill (MIT): https://github.com/Leonxlnx/taste-skill
- Vercel Web Interface Guidelines: https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines

## Applied project rules
Design for an engineering identity, not a SaaS landing page. Use real disciplines, work and writing; no placeholder or decorative metrics. Preserve existing routes and content. Use restrained, subject-specific diagrams, semantic elements, keyboard support, mobile layouts and reduced-motion support. Avoid decorative gradients, stock cards, repetitive eyebrows and arbitrary numbering. Use CSS variables and a coherent type scale; keep client-side JS small.

Architecture is the provisional default: deep blueprint navy (#142235), paper white (#f3f1e8), signal blue (#a8c9ec), diagram slate (#485c75). The engineering sketchbook uses pale technical paper and an index layout; Laboratory uses warm industrial instrumentation and a modular workbench; Editorial uses a subdued green-white reading surface and asymmetrical article composition. No final concept has been selected.

## Release gate
Run HTML/JS validation and actual browser checks at 1440, 390 and 320px for every concept. Verify keyboard and touch interaction, overflow, deep links and asset integrity. Inspect screenshots before claiming visual acceptance; measure Lighthouse before claiming the performance target. Existing dev route /interactive/ is the only deployment target. Do not deploy to main or replace the classic site without approval. No extra runtime packages or containers.
