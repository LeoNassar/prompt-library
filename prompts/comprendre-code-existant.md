# Comprendre une application existante

## Quand l'utiliser
Je reprends une application que je ne connais pas (application métier, outil interne, vieux projet) et je dois la maintenir ou la corriger.

## Le prompt

```text
Je reprends cette application et je ne la connais pas encore. Ne modifie aucun fichier.

Lis le code et explique-moi :
1. À quoi sert l'application et qui l'utilise (d'après le code, les noms, la documentation).
2. Comment la lancer et comment lancer les tests. Lance-les et donne-moi le vrai résultat.
3. L'architecture : les dossiers importants, le point d'entrée, le chemin d'une requête
   de l'interface jusqu'à la base de données.
4. Le modèle de données : les tables ou entités principales et leurs liens.
5. Les intégrations : API, ERP, authentification, fichiers, tâches planifiées.
6. Les règles métier sensibles (montants, numérotation, droits d'accès, validations).
7. Les zones à risque : code sans test, duplications, TODO, dépendances anciennes.

Pour chaque point, cite les fichiers (chemin:ligne). Si tu n'es pas sûr, dis-le
au lieu de deviner. Termine par les 5 questions que je devrais poser à l'équipe.
```

## Pourquoi il est écrit ainsi
- **« Ne modifie aucun fichier »** : un agent a tendance à « améliorer » ce qu'il lit. Ici, on observe seulement.
- **Lancer les tests tout de suite** donne l'état de départ réel. Si un test échoue déjà, je le sais avant de toucher à quoi que ce soit.
- **Citer `chemin:ligne`** me permet de vérifier chaque affirmation au lieu de croire un résumé.
- **« Dis-le au lieu de deviner »** réduit les explications inventées.
- **Les questions à l'équipe** : ce que le code ne dit pas (pourquoi une règle existe) se demande aux gens.

## Ce que je vérifie après
- J'ouvre 2 ou 3 fichiers cités pour contrôler que l'explication est juste.
- Je lance moi-même l'application et les tests.
- Je garde le résumé dans la documentation du projet ou dans un `CLAUDE.md` (voir [`regles/`](../regles/)).
