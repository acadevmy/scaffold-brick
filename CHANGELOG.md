# 0.3.0

- Tool di commit e release aggiornati: commitlint 21.3.0, husky 9.1.7,
  semantic-release 25 con `@semantic-release/changelog` 7, `exec` 7 e `git`
  11, nx 24.1.0, pnpm 12.25.1.
- `engines.node` diventa `^22.22.2 || >=24.15.0`, il minimo richiesto da
  `@semantic-release/changelog` 7 e `@semantic-release/git` 11.
- Hook di husky senza le righe `husky.sh`, deprecate in husky 9.1 e rimosse in
  husky 10.
- Tolto `requiredScripts` da `pnpm-workspace.yaml`: lo scaffold non impone
  script alle brick, e le applicazioni Directus e Cypress non hanno `build` o
  `test`. Gli script di root usano `nx run-many`, che salta i progetti senza
  quel target.
- dotenv 18 e `@dotenv-run/core` 1.3.8. dotenv 18 non legge più `.env.vault`:
  lo scaffold usa `@dotenv-run/core`, che ha il suo dotenv 16.

# 0.2.0

- pnpm 12 (`packageManager: pnpm@12.16.1`) e Node.js `>=22.12.0`, richiesti
  dalle applicazioni Next.js 16.4.
- Impostazioni di workspace spostate in `pnpm-workspace.yaml`: pnpm 11+ non
  legge più il campo `"pnpm"` del `package.json` né le impostazioni del
  `.npmrc` di progetto (`requiredScripts`, `supportedArchitectures`,
  `autoInstallPeers`).
- Node.js forzato a 24.22.2 con `devEngines.runtime` (`onFail: download`), al
  posto di `executionEnv.nodeVersion`: pnpm scarica quella versione e la usa
  per ogni script, qualunque sia il Node installato sulla macchina.
- `allowBuilds` per le dipendenze con script di installazione delle
  applicazioni Next.js, Angular e NestJS: senza, pnpm 12 fallisce con
  `ERR_PNPM_IGNORED_BUILDS` e la devmy CLI installa senza terminale.
- nx 24.0.3 (nx 19 non legge il lockfile di pnpm 12); `affected.defaultBase`
  diventa `defaultBase`.

# 0.1.0+1

- Prima release.
