# CLAUDE.md : modèle

<!--
Modèle de fichier de contexte pour Claude Code, à placer à la racine du projet.
Remplacer les parties {{ }} et supprimer les sections inutiles.
Exemple complet et réel : https://github.com/LeoNassar/facto/blob/main/CLAUDE.md
-->

## Le projet en bref
- {{À quoi sert l'application, pour qui.}}
- Stack : {{langage + version, framework, base de données}}.
- {{Où elle tourne : poste local, serveur interne, intégrations (ERP, API, authentification).}}

| Dossier / fichier | Rôle |
|---|---|
| `{{chemin}}` | {{rôle}} |

## Commandes
```
{{installer les dépendances}}
{{lancer l'application}}
{{lancer tous les tests}}       # doivent rester verts
{{lancer un seul test}}
```

## Règles métier à ne jamais casser
1. {{Ex. : un document validé ne se modifie plus, on crée un avoir.}}
2. {{Ex. : les montants sont en centimes entiers, jamais en nombres à virgule.}}
3. {{Ex. : seul un responsable peut valider une commande.}}

## Sécurité
- Toutes les saisies sont validées côté serveur.
- Requêtes SQL toujours paramétrées.
- Droits d'accès vérifiés sur chaque route, pas seulement dans l'interface.
- Aucun secret dans le code ni dans les logs : {{où sont les secrets : variables d'environnement…}}.

## Style du code
- Suivre le style du fichier modifié.
- {{Langue des messages d'erreur, conventions de nommage, format des commits.}}
- Pas de nouvelle dépendance sans me le demander.

## Façon de travailler
1. Lire le code concerné et ses tests avant de proposer un changement.
2. Une tâche à la fois, la plus petite modification possible, pas de refonte non demandée.
3. Traiter les cas limites : vide, zéro, seuils, doublons, données mal formées, double envoi.
4. Ajouter ou mettre à jour un test pour chaque correction ou nouvelle règle.
5. Lancer toute la suite de tests avant de dire que c'est fini, et donner le vrai résultat.
6. En cas de doute sur une règle métier : demander, ne pas deviner.
