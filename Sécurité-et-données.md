# Sécurité et données

## Tes données
- **Tout reste sur ton téléphone** : ni compte, ni publicité, ni suivi, ni envoi.
- Les données du suivi **ne sont pas chiffrées** par l'application : elles sont protégées par le verrouillage du téléphone. Le code de l'application verrouille l'écran, il ne chiffre pas.
- **Sauvegarde** : *Plus > Réglages > Sauvegarde > Sauvegarder maintenant*. Choisis **Exporter chiffré** pour protéger le fichier par une phrase secrète.
- **Copies automatiques** dans Chrome (7 jours) et avant chaque import ou effacement.
- Vider les données de Chrome efface tout : exporte avant.

## Boîte à avis
Les avis sont **chiffrés sur le téléphone** (ECDH P-256, HKDF-SHA256, AES-256-GCM) puis envoyés par la messagerie de ton choix. Seul le propriétaire peut les lire. Aucun serveur.

## Intégrité
L'application vérifie les empreintes de ses fichiers et la signature Ed25519 KVES (*Plus*). La CI refuse un `app.js` qui ne correspond pas à `app.source.js`.

## Dépôt GitHub
Détection des secrets et protection à l'envoi, Dependabot, CodeQL, règle **Protection main**, double authentification du propriétaire.

## Signaler une faille
Onglet **Security** > **Report a vulnerability**, ou dans l'application *Plus > Donner mon avis* (type « Problème »).
