@AGENTS.md

# RY Setup handoff

- Use the latest GitHub `main` as the production baseline. Start changes on a separate branch because Hostinger automatically deploys pushes to `main`.
- Ask for explicit approval before merging or pushing a production release. Ask for separate approval before changing Hostinger, Sanity, Tag Manager, tracking, or customer-data integrations.
- Explain setup and troubleshooting in detailed numbered steps. Prefer browser dashboard steps. Name exact buttons, fields, expected results, and what to share back.
- Keep secrets in the owning platform's secure settings. Keep production tokens out of repository files, prompts, screenshots, and build output.
- Read `PROJECT_BRIEF.md`, `ROADMAP.md`, `docs/technical-launch.md`, `docs/analytics-setup.md`, and `integrations/sanity-deploy/README.md` before changing those areas.
