# Développement et tests

## Publier une version
1. Modifier `app.source.js` (et `donnees.js`, `styles.css`, `langues.js` si besoin).
2. Mettre à jour `VERSION` (app.source.js), `CACHE` (sw.js), `version.json`, `README.md`, `MISE-A-JOUR.txt`.
3. Construire :
   ```
   cd tests && npm ci && cd ..
   NODE_PATH=tests/node_modules node build.js
   ```
   Cela écrit `app.js` et recalcule les empreintes de `SIGNATURE-KVES.txt`.
4. Tester : `node securite.js` puis `node tests/run.js` (environ 4 minutes, plus de 400 vérifications).
5. **Signer** avec l'outil privé KVES, puis envoyer sur `main`.

## Vérification automatique (GitHub Actions)
| Workflow | Quand | Ce qu'il vérifie |
|---|---|---|
| **Verification** | chaque envoi, chaque PR, chaque lundi | `securite.js`, `build.js --check` (app.js = source), tous les tests |
| **CodeQL** | chaque envoi, chaque PR, chaque lundi | failles dans le JavaScript et les workflows |
| **Dependabot** | chaque semaine | actions GitHub, Playwright et terser |
