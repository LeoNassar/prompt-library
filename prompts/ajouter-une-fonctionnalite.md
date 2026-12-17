# Ajouter une fonctionnalité

## Quand l'utiliser
Une tâche précise, issue du découpage d'un besoin (voir [cahier-des-charges-en-taches](cahier-des-charges-en-taches.md)).

## Le prompt

```text
Tâche : {{ce qu'il faut ajouter, en une ou deux phrases}}
Pour qui et pourquoi : {{l'utilisateur et le besoin}}
C'est fini quand : {{critères vérifiables, ex. « le bouton exporte un CSV avec ces colonnes »}}
Hors sujet pour cette tâche : {{ce qu'il ne faut PAS faire}}

Avant de coder :
- Lis les fichiers concernés et leurs tests, et suis les conventions du projet (CLAUDE.md).
- Donne-moi ton plan en quelques lignes : fichiers modifiés, changement de la base
  de données s'il y en a, et les cas limites que tu vas traiter.

Ensuite :
- Code par petites étapes, en ajoutant les tests au fur et à mesure.
- Valide toutes les saisies côté serveur, utilise des requêtes SQL paramétrées,
  et vérifie les droits d'accès si la fonctionnalité en a besoin.
- Lance toute la suite de tests et montre le résultat.
- Termine par un résumé : ce qui a changé, ce qui n'est pas couvert, ce que je dois tester à la main.
```

## Pourquoi il est écrit ainsi
- **« C'est fini quand »** donne à l'agent un objectif vérifiable au lieu d'un « fais au mieux ».
- **« Hors sujet »** évite qu'il élargisse la tâche de lui-même.
- **Le plan d'abord** : corriger une mauvaise direction coûte une phrase avant le code, et une heure après.
- **Sécurité dans le prompt** : saisies, SQL et droits d'accès sont les oublis les plus fréquents du code généré.
- **« Ce qui n'est pas couvert »** : je préfère qu'il me dise ses limites plutôt que de les découvrir en recette.

## Ce que je vérifie après
- Je teste moi-même le parcours utilisateur, pas seulement les tests automatiques.
- Je relis le code avec [relire-du-code-genere](relire-du-code-genere.md).
- Un commit par tâche, avec un message clair, pour pouvoir revenir en arrière.
