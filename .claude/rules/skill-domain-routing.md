# Skill Domain Routing

When a user's task involves a specific domain, use these decision trees to pick the RIGHT skill based on user intent.

## Frontend / UI

```
User wants to...
├── Replicate a mockup, screenshot, or video    → /vit:frontend-design
├── Build React/TS components with best practices → /vit:frontend-development
├── Style with Tailwind CSS + shadcn/ui          → /vit:ui-styling
├── Choose colors, fonts, layout, design system  → /vit:ui-ux-pro-max
├── Audit existing UI for accessibility/UX       → /vit:web-design-guidelines
├── Apply React performance patterns             → /vit:react-best-practices
├── Build with Stitch (AI design generation)     → /vit:stitch
├── Create 3D / WebGL / Three.js experience      → /vit:threejs
├── Write GLSL shaders / procedural graphics     → /vit:shader
└── Build programmatic video with Remotion       → /vit:remotion
```

## Codebase Understanding

```
User wants to...
├── Quick file search, locate specific code     → /vit:scout
├── Onboard a new repo / dump codebase for LLM  → /vit:repomix
├── Semantic go-to-definition, find-usages      → /vit:gkg
└── Build a queryable knowledge graph from code → /vit:graphify
```

## Backend / API

```
User wants to...
├── Build REST/GraphQL API (NestJS, FastAPI, Django) → /vit:backend-development
├── Add authentication (OAuth, JWT, passkeys)        → /vit:better-auth
└── Integrate payments (Stripe, Polar, SePay)        → /vit:payment-integration
```

## Database

```
User wants to...
├── Design schemas, write SQL/NoSQL queries     → /vit:databases
├── Optimize indexes, migrations, replication   → /vit:databases
└── Add auth with database-backed sessions      → /vit:better-auth
```

## Infrastructure / Deployment

```
User wants to...
├── Deploy to Vercel, Netlify, Railway, Fly.io   → /vit:deploy
└── Docker, Kubernetes, CI/CD pipelines, GitOps   → /vit:devops
```

## Security

```
User wants to...
├── STRIDE/OWASP security audit with auto-fix    → /vit:security
├── Scan for secrets, vulnerabilities, OWASP patterns → /vit:security-scan
└── OSINT / CTI / threat-intel investigation     → /vit:cti-expert
```

## AI / LLM

```
User wants to...
├── Optimize context, agent architecture, memory → /vit:context-engineering
├── Generate llms.txt, LLM-friendly docs         → /vit:llms
├── Build AI agents with Google ADK              → /vit:google-adk-python
├── Generate/analyze images, audio, video with AI → /vit:ai-multimodal
└── Learn the autoresearch pattern / find the right family member → /vit:autoresearch
```

## MCP (Model Context Protocol)

```
User wants to...
├── Build a new MCP server                       → /vit:mcp-builder
├── Convert existing code into CLI/MCP server    → /vit:agentize
├── Discover and execute MCP tools               → /vit:use-mcp
└── Target a real Chrome profile through browser MCP → /vit:chrome-profile
```

## Testing / Browser

```
User wants to...
├── Run test suites, coverage reports, TDD          → /vit:test
├── Test strategy + Playwright/Vitest/k6 runner     → /vit:web-testing
├── Drive the user's real Chrome profile/cookies    → /vit:chrome-profile
└── Browser automation/testing without real user cookies → /vit:agent-browser
```

## Media

```
User wants to...
├── Process video/audio (FFmpeg), images (ImageMagick) → /vit:media-processing
└── Generate AI images (Imagen, Nano Banana)           → /vit:ai-artist
```

## Documentation

```
User wants to...
├── Update project docs (codebase-summary, PDR)   → /vit:docs
├── Search library/framework docs (context7)      → /vit:docs-seeker
├── Discover skills by capability / "is there a skill" → /vit:find-skills
├── Build docs site with Mintlify                 → /vit:mintlify
├── Inline doc diagrams (Mermaid v11)             → /vit:mermaidjs-v11
├── Publish-grade SVG/PNG diagrams (architecture) → /vit:tech-graph
├── Read long-form docs / RFCs / specs in browser → /vit:markdown-novel-viewer
├── Generate session hand-off / EOD summary       → /vit:watzup
└── Sprint retrospective from git history         → /vit:retro
```

## Documents / Office Files

```
User wants to...
├── Create / edit / extract from .docx (Word)         → /vit:docx
├── Create / edit / extract from .pdf (forms, tables) → /vit:pdf
├── Create / edit / extract from .pptx (PowerPoint)   → /vit:pptx
└── Create / edit / extract from .xlsx (spreadsheets) → /vit:xlsx
```

## Content / Copy

```
User wants to...
├── Write landing page, email, headline copy     → /vit:copywriting
├── Brand identity, logos, banners               → /ckm:design
└── Create Excalidraw diagrams                   → /vit:excalidraw
```

## Frameworks

```
User wants to...
├── Next.js App Router, RSC, Turborepo           → /vit:web-frameworks
├── TanStack Start/Form/AI                       → /vit:tanstack
├── React Native, Flutter, SwiftUI               → /vit:mobile-development
└── Shopify apps, Polaris, Liquid templates       → /vit:shopify
```

## Usage Notes

- Pick ONE skill per distinct user intent
- If a task spans two domains (e.g. "build + deploy"), suggest the primary skill and mention the secondary
- Domain skills combine with core workflow: `/vit:plan` → domain skill → `/vit:cook`
- Skills not listed here are either core workflow skills (see `skill-workflow-routing.md`) or utility skills activated on demand (e.g. `/vit:ask`, `/vit:preview`, `/vit:sequential-thinking`)
