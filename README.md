# prompt-library

Ma bibliothèque de prompts, de règles de contexte et d'exemples pour développer des applications avec des agents IA (Claude Code, Cursor, GitHub Copilot…).

Un agent IA écrit vite, mais il se trompe avec assurance. Ces prompts servent à trois choses : **bien cadrer la demande**, **forcer l'agent à vérifier avant de conclure**, et **me laisser contrôler le résultat**.

## Ma méthode en 4 temps

| Étape | Ce que je fais | Prompt |
|---|---|---|
| 1. Comprendre | Faire lire le code existant avant toute modification | [comprendre-code-existant](prompts/comprendre-code-existant.md) |
| 2. Découper | Transformer un besoin en petites tâches vérifiables | [cahier-des-charges-en-taches](prompts/cahier-des-charges-en-taches.md) |
| 3. Instruire et itérer | Une tâche = une demande précise, avec contexte et critères de fin | [corriger-un-bug](prompts/corriger-un-bug.md) · [ajouter-une-fonctionnalite](prompts/ajouter-une-fonctionnalite.md) · [workflow-n8n](prompts/workflow-n8n.md) |
| 4. Vérifier | Tests, cas limites, relecture critique du code généré | [ecrire-des-tests](prompts/ecrire-des-tests.md) · [relire-du-code-genere](prompts/relire-du-code-genere.md) |

Et pour finir proprement : [documenter](prompts/documenter.md).

## Contenu

```
prompt-library/
├── prompts/      prompts réutilisables, un fichier par situation
├── regles/       modèles de fichiers de contexte pour les agents
│   ├── CLAUDE.md                  Claude Code
│   ├── cursor-rules.mdc           Cursor (.cursor/rules/)
│   └── copilot-instructions.md    GitHub Copilot (.github/)
└── exemples/     cas réels : ce que l'IA ou moi avions raté, et comment ça a été repéré
```

Chaque prompt suit le même plan : **quand l'utiliser**, **le prompt** à copier, **pourquoi il est écrit ainsi**, et **ce que je vérifie après**.
Les parties entre `{{ }}` sont à remplacer.

## Les règles que je m'impose

1. **L'agent lit avant d'écrire.** Pas de modification d'un fichier qu'il n'a pas ouvert.
2. **Une demande, une tâche.** Les grosses demandes donnent du code gros et faux.
3. **Le contexte est écrit, pas répété.** Les règles du projet vivent dans un fichier (`CLAUDE.md`…), versionné avec le code.
4. **Pas de « c'est fait » sans preuve.** Les tests sont lancés, et leur vrai résultat est montré.
5. **Je relis tout ce qui touche aux données, aux montants et aux accès.** C'est là qu'une erreur coûte cher.
6. **Je ne donne jamais à un outil en ligne** de mot de passe, de clé ou de donnée personnelle.

## Exemples réels

Les fichiers de [`exemples/`](exemples/) racontent des erreurs repérées sur mes projets ([Facto](https://github.com/LeoNassar/facto) et [facto-relances-n8n](https://github.com/LeoNassar/facto-relances-n8n)) : ce qui s'est passé, comment c'est apparu, et la correction. Chaque exemple renvoie au commit ou au test qui le prouve.

| Exemple | Ce qu'il montre |
|---|---|
| [Un test qui ne passait que sur ma machine](exemples/01-test-qui-ne-passait-que-sur-ma-machine.md) | Lancer les tests dans un environnement neuf, rôle de la CI |
| [Une relance qui mentait au client](exemples/02-une-relance-qui-mentait-au-client.md) | Du code généré juste sur les chiffres mais faux dans ce qu'il affirme |
| [Ce que l'exécution réelle a révélé](exemples/03-ce-que-l-execution-reelle-a-revele.md) | Des tests verts ne suffisent pas : exécution de bout en bout dans n8n |
