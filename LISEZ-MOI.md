# Mises à jour des applis

Ce dossier `ota/` héberge les mises à jour de **BpCord** et **Boîte à outils** (code uniquement, aucun mot de passe ni token).
Les applis le lisent à chaque ouverture et se mettent à jour seules.

- `ota/<app>.json` : numéro de version + lien du code.
- `ota/<app>.zip` : le code de l'appli.

⚠️ Quiconque modifie ce dépôt peut changer le code de tes applis. Garde la double authentification activée sur ton compte GitHub.
