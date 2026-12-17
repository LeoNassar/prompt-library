<!--
Modèle d'instructions pour GitHub Copilot, à placer dans .github/copilot-instructions.md.
Copilot les ajoute automatiquement au contexte de ses réponses dans ce dépôt.
-->

# Instructions pour Copilot : projet {{nom}}

{{À quoi sert l'application, pour qui.}} Stack : {{langage + version, framework, base de données}}.

## Conventions
- Suivre le style des fichiers existants.
- {{Langue des messages d'erreur, nommage, format des commits.}}
- Pas de nouvelle dépendance sans raison forte.

## Règles métier
- {{règle 1}}
- {{règle 2}}

## Sécurité
- Saisies validées côté serveur, requêtes SQL paramétrées, droits vérifiés sur chaque route.
- Jamais de secret dans le code ni dans les logs.

## Tests
- Commande : `{{commande}}`.
- Chaque correction de bug ou nouvelle règle s'accompagne d'un test, cas limites compris
  (vide, zéro, seuils, doublons, données mal formées).
