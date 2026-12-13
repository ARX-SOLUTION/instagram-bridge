# Retired workspace

Do not recreate an application in instagram-bridge. There are exactly three active repositories (the last one is a local MCP server for Claude):

- ../instagrambot-api/CLAUDE.md — NestJS + DDD API. Mandatory rules: ../instagrambot-api/docs/STRUCTURE.md; flows: ../instagrambot-api/docs/SYSTEM.md.
- ../instagrambot-web/CLAUDE.md — React web. Mandatory rules: ../instagrambot-web/docs/STRUCTURE.md; UI specification: ../instagrambot-web/design.md.
- ../instagrambot-mcp/README.md — local MCP server (Claude acts through personal API tokens). HTTP only; no shared code with the API.

Each repository owns its pnpm lockfile, CI and deployment. Preserve local secrets and unrelated work. Do not commit, push, deploy or delete remote resources without explicit authorization.
