# Concevoir un workflow n8n

## Quand l'utiliser
Automatiser une tâche répétitive entre des outils : fichiers, base de données, API, ERP, e-mails.

## Le prompt

```text
Je veux automatiser avec n8n (version {{version}}) :
{{la tâche répétitive, qui la fait aujourd'hui, à quelle fréquence}}

Entrées : {{source des données : fichier, API, base, formulaire, avec un exemple réel anonymisé}}
Sorties : {{ce qui doit être produit ou envoyé, et à qui}}
Contraintes : {{données sensibles, validation humaine avant envoi, horaires, volumes}}

1. Propose d'abord le schéma du workflow : déclencheur, puis chaque nœud avec son rôle.
   Préfère les nœuds standards de n8n ; utilise un nœud Code seulement pour la logique métier.
2. Pour chaque nœud Code : écris le code dans un fichier séparé, testable sans n8n,
   avec des tests sur les cas limites (données vides, mal formées, doublons, encodage).
3. Dis-moi ce qui se passe en cas d'erreur à chaque étape (fichier absent, API en panne,
   donnée invalide) et comment je serai prévenu.
4. Rien ne doit être envoyé à l'extérieur (e-mail, API) sans que je l'aie validé.
5. Donne le workflow en JSON importable et la procédure pour le tester dans n8n.
```

## Pourquoi il est écrit ainsi
- **Un exemple réel des données** : la plupart des bugs d'automatisation viennent du format réel (séparateur, BOM, virgule décimale, en-têtes).
- **Le code hors de n8n** : un nœud Code non testé est une boîte noire. En fichier séparé, il se teste et se versionne avec Git.
- **Les erreurs à chaque étape** : un workflow planifié qui échoue en silence est pire que pas de workflow.
- **La validation humaine** : une automatisation qui écrit à des clients doit d'abord prouver qu'elle ne se trompe pas.

## Ce que je vérifie après
- J'importe le workflow et je l'exécute vraiment dans n8n, nœud par nœud, avec les vraies données d'exemple.
- Je lis la sortie finale comme le destinataire la lirait.
- Le JSON du workflow est versionné, et la CI vérifie qu'il correspond au code testé.

Exemple réel : [facto-relances-n8n](https://github.com/LeoNassar/facto-relances-n8n), et [ce que l'exécution réelle a révélé](../exemples/03-ce-que-l-execution-reelle-a-revele.md).
