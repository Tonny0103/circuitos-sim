<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## Commits por trabalho

Ao encerrar cada trabalho, crie um commit semântico no formato Conventional Commits
(`feat:`, `fix:`, `docs:`, `test:`, `refactor:` ou `chore:`), com mensagem que descreva
a mudança. Inclua somente os arquivos daquele trabalho e verifique o estado do Git
antes e depois do commit. Não inclua alterações alheias nem faça push sem pedido
explícito do usuário. Se o usuário pedir para não criar commit, respeite essa instrução.
