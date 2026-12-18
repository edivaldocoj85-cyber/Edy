# Skills e plugins para Claude Code

128 skills, 4 agentes e 7 plugins.

## Instalar

Extraia o `.zip` e, dentro da pasta extraida, rode:

- Windows: `powershell -ExecutionPolicy Bypass -File .\install.ps1`
- macOS / Linux: `bash install.sh`

Depois reinicie o Claude Code. Skills que voce ja tiver com o mesmo nome sao mantidas.
Para instalar so as skills: `-SemPlugins` (Windows) ou `--sem-plugins` (macOS/Linux).

## Plugins

Nao vao dentro do zip: o instalador baixa cada um do repositorio oficial.

- `vercel@claude-plugins-official` - https://github.com/anthropics/claude-plugins-official
- `superpowers@claude-plugins-official` - https://github.com/anthropics/claude-plugins-official
- `frontend-design@claude-plugins-official` - https://github.com/anthropics/claude-plugins-official
- `humanizer@humanizer` - https://github.com/blader/humanizer
- `hyperframes@hyperframes` - https://github.com/heygen-com/hyperframes
- `agent-skills@addy-agent-skills` - https://github.com/addyosmani/agent-skills
- `finance@knowledge-work-plugins` - https://github.com/anthropics/knowledge-work-plugins

`superpowers` muda bastante o jeito do Claude trabalhar; para desligar: `claude plugin disable superpowers@claude-plugins-official`.

## Precisa de configuracao sua

Nenhuma chave ou conta vem no pacote.

- `playwright-skill`: rode `npm install` na pasta da skill.
- `gws-*`: instale o CLI `gws` (https://github.com/googleworkspace/cli) e entre com a sua conta Google.
- `openrouter-img` (e `img-to-html`, que a usa): defina a sua `OPENROUTER_API_KEY`. Os comandos citam `~/.agents/skills/`; aqui a skill fica em `~/.claude/skills/`.
- `reverse-engineer-anything`: precisa do servidor MCP REA.
- `figma`, `jira-assistant`, `confluence-assistant`, `sentry`: precisam da sua conta em cada servico.
- `voz-clonada`: precisa do WanGP (https://github.com/deepbeepmeep/Wan2GP), placa de video compativel e uns 15 GB livres. Nenhuma voz vem junto: grave a sua ou use a de quem autorizou.
- `impeccable`: baixa o proprio executavel no primeiro uso.

## Skills

- accessibility
- ai-cold-outreach
- ai-pricing
- ai-sdr
- ai-seo
- ai-ugc-ads
- aws-advisor
- banner-design
- best-practices
- brand
- chrome-devtools
- cloudflare-deploy
- codenavi
- coding-guidelines
- component-common-domain-detection
- component-flattening-analysis
- component-identification-sizing
- confluence-assistant
- content-to-pipeline
- core-web-vitals
- coupling-analysis
- create-adr
- create-rfc
- cursor-subagent-creator
- decomposition-planning-roadmap
- design
- design-system
- docs-writer
- domain-analysis
- domain-identification-grouping
- evolutionary-modular-architecture
- excalidraw-studio
- expansion-retention
- figma
- figma-implement-design
- frontend-blueprint
- frontend-design
- gh-address-comments
- gh-fix-ci
- gtm-engineering
- gtm-metrics
- gws-calendar
- gws-calendar-agenda
- gws-calendar-insert
- gws-docs
- gws-docs-write
- gws-drive
- gws-drive-upload
- gws-gmail
- gws-gmail-read
- gws-gmail-reply
- gws-gmail-triage
- gws-shared
- gws-sheets
- gws-sheets-append
- gws-sheets-read
- gws-workflow-meeting-prep
- harness-eval
- html-ppt
- html-ppt-weekly-report
- img-to-html
- immersive-editorial-web-design
- impeccable
- jira-assistant
- lead-enrichment
- learning-opportunities
- legacy-migration-planner
- mermaid-studio
- migrate-radix-to-base
- modular-decomposition
- modular-design-principles
- multi-platform-launch
- nestjs-modular-monolith
- netlify-deploy
- not-your-babysitter
- notebooklm
- nx-ci-monitor
- nx-generate
- nx-run-tasks
- nx-workspace
- openrouter-img
- paid-creative-ai
- partner-affiliate
- perf-astro
- perf-lighthouse
- perf-web-optimization
- playwright-cli
- playwright-skill
- positioning-icp
- rails-dev
- react-best-practices
- react-composition-patterns
- react-native-expert
- render-deploy
- reverse-engineer-anything
- sales-motion-design
- security-best-practices
- security-ownership-map
- security-threat-model
- sentry
- seo
- shadcn
- shopify-developer
- skill-architect
- slides
- social-selling
- solo-founder-gtm
- spec-driven-eval
- subagent-creator
- tactical-ddd
- technical-design-doc-creator
- the-fool
- the-judge
- the-jury
- tlc-discover
- tlc-generative-engine-optimization
- tlc-implement
- tlc-plan
- tlc-spec-driven
- tlc-spec-lean
- to-wireframe
- ui-styling
- ui-ux-pro-max
- vercel-deploy
- video-outreach
- voz-clonada
- web-design-guidelines
- web-quality-audit

## Creditos

As skills sao de seus respectivos autores; a licenca de cada uma esta no `SKILL.md` ou `LICENSE.txt` dela, quando informada.
