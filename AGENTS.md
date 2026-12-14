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

## Git Flow e versionamento semântico

- Use `main` para versões publicadas e `dev` como branch de integração. Para trabalho
  comum, crie uma branch `codex/feature/<tema>` a partir de `dev` e integre-a de volta
  em `dev` quando aprovada. Preserve alterações preexistentes ao trocar de branch.
- Prepare uma publicação em `codex/release/<versao>` a partir de `dev`, limitando-a a
  estabilização, documentação e ajuste da versão. Ao concluir a publicação, integre
  a release em `main` e `dev` e crie a tag `v<versao>` sobre o commit publicado.
- Para correção urgente de uma versão já publicada, crie `codex/hotfix/<versao>` a
  partir de `main`; depois integre a correção em `main` e `dev` e marque a nova versão.
- Não faça merge, push, tag ou publicação sem autorização do usuário para essa etapa.
  Criar branches e commits locais do trabalho solicitado faz parte do fluxo normal.
- Adote SemVer (`MAJOR.MINOR.PATCH`) para versões publicadas: incremente MAJOR quando
  houver incompatibilidade no contrato público, MINOR para funcionalidade compatível
  e PATCH para correção compatível. Considere links compartilhados, formato de dados
  e comportamento documentado ao avaliar compatibilidade. Antes de `1.0.0`, registre
  explicitamente mudanças incompatíveis, pois a versão `0.x` ainda é instável.
- Defina a próxima versão na preparação da release, não a cada commit. Mantenha
  `package.json` e `package-lock.json` sincronizados. Use `feat:` e `fix:` para indicar
  a intenção dos commits e `!` ou `BREAKING CHANGE:` para incompatibilidades; a
  mensagem do commit não substitui a decisão de versionar e criar a tag da release.

## Pull requests e aprovação

- Integre `codex/feature/*` em `dev`, e `codex/release/*` ou `codex/hotfix/*` em `main`,
  por pull request. Não faça merge direto entre essas branches.
- Ao preparar um PR, gere automaticamente um título semântico e uma descrição completa
  a partir do diff e das verificações reais. Use as seções de
  `.github/pull_request_template.md`: resumo, validação, impacto e riscos e
  especificação relacionada. Remova instruções e campos vazios antes de abrir o PR.
- Defina explicitamente a branch de destino ao criar o PR. Se usar GitHub CLI,
  `gh pr create --base dev --fill` preenche título e corpo a partir dos commits;
  revise e complemente o corpo antes de enviá-lo. Ao usar a integração GitHub,
  envie título e descrição já preparados.
- O usuário faz a decisão final de merge no GitHub, sem exigência de aprovação formal
  de outro revisor. Não aprove PR em nome do usuário nem habilite auto-merge sem
  pedido explícito. Aguarde a CI e a revisão do usuário antes de integrar.
