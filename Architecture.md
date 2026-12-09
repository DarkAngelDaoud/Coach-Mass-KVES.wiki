# Architecture

PWA hors ligne, sans serveur ni dépendance d'exécution. Scripts classiques partagés dans une même portée.

| Fichier | Rôle |
|---|---|
| `index.html` | Page unique, CSP stricte |
| `theme-init.js` | Thème clair/sombre appliqué avant l'affichage |
| `avis-config.js` | Clé publique de la boîte à avis |
| `langues.js` | Textes : français (référence), anglais, arabe, darija |
| `donnees.js` | Exercices, figures animées, repas, courses, muscles |
| `app.source.js` | **Code lisible : c'est le fichier à modifier** |
| `app.js` | Généré par `build.js` (minifié) : ne jamais le modifier à la main |
| `sw.js` | Service worker : cache, mise à jour sur accord, rappels |
| `SIGNATURE-KVES.txt/.sig` | Empreintes SHA-256 et signature Ed25519 |
| `securite.js`, `tests/run.js` | Contrôle de sécurité et tests automatiques |

Ordre de chargement : `theme-init.js` → `avis-config.js` → `langues.js` → `donnees.js` → `app.js`.

## Données
Un objet `D` (profil, journaux, mesures, séances, niveaux, avis) enregistré en JSON dans `localStorage['coach-masse-v1']`. Tout ce qui est lu passe par `cleanProfile` / `cleanV`. Copies automatiques dans IndexedDB et copie de sécurité dans le cache `coach-masse-safe`.

## Affichage
`render()` reconstruit l'écran courant (onglets `today`, `train`, `meals`, `track`, `history`, `more`). Les clics passent par `data-act`. Toute donnée affichée passe par `esc()` ; le nombre d'`innerHTML` est contrôlé par `securite.js`.

## Langues
La phrase française est la clé. `trText` traduit à la volée les textes du DOM ; les tests signalent les traductions manquantes.

Détails complets : `ARCHITECTURE.md` dans le dépôt.
