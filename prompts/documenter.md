# Documenter

## Quand l'utiliser
À la fin d'une tâche, avant une livraison en recette, ou quand je passe une application à quelqu'un d'autre.

## Le prompt

```text
Écris ou mets à jour la documentation de {{application / module}} pour {{public : développeur
qui reprend le projet, utilisateur métier, ou équipe de recette}}.

Uniquement ce qui est vrai dans le code actuel : vérifie chaque commande et chaque chemin
que tu cites. Si une information manque, écris « à compléter » au lieu d'inventer.

Selon le public :
- Développeur : à quoi sert le projet, comment l'installer, le lancer, lancer les tests,
  l'architecture en quelques lignes, les règles métier à ne pas casser.
- Utilisateur : comment faire les tâches courantes, pas à pas, et que faire en cas d'erreur.
- Recette : ce qui a changé dans cette version, ce qu'il faut tester, avec quelles données.

Phrases courtes, pas de jargon inutile, exemples concrets.
```

## Pourquoi il est écrit ainsi
- **Un public précis** : une documentation pour tout le monde n'est utile à personne.
- **« Vérifie chaque commande »** : une commande de README qui ne marche pas fait perdre confiance dans tout le reste.
- **« À compléter » plutôt qu'inventer** : un agent comble les trous avec des choses plausibles mais fausses.

## Ce que je vérifie après
- Je suis moi-même la procédure d'installation sur une machine ou un dossier propre.
- Je retire ce qui décrit une intention plutôt que ce qui existe vraiment.
