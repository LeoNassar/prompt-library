# Ce que l'exécution réelle a révélé

**Projet :** [facto-relances-n8n](https://github.com/LeoNassar/facto-relances-n8n), workflow n8n de relance des factures impayées

## Ce qui s'est passé
Le code des nœuds Code était testé sans n8n, et tous les tests passaient. Le workflow a ensuite été importé dans un vrai n8n (version 2.50) et lancé sur un export d'exemple. Tout s'est exécuté jusqu'au dernier nœud, qui a échoué :

```
NodeApiError: The file or directory does not exist
```

## La cause
Le workflow écrivait le rapport dans un sous-dossier `relances/`. Le nœud « Read/Write Files from Disk » de n8n **ne crée pas** les dossiers manquants. Sur un poste où le sous-dossier n'existe pas, c'est-à-dire chez tout nouvel utilisateur, le workflow aurait échoué à chaque exécution.

## La correction
Le rapport est écrit directement dans le dossier d'export, qui existe forcément puisque le workflow vient d'y lire le CSV. Le README indique où trouver le rapport.

## Autres points vérifiés grâce à l'exécution réelle
- Les versions des nœuds utilisées existent bien dans la version de n8n installée.
- Les noms d'options du nœud CSV (`delimiter`, `headerRow`) sont les bons.
- n8n limite les dossiers accessibles en lecture et en écriture (`N8N_RESTRICT_FILE_ACCESS_TO`). C'est documenté dans le README.

## Ce que j'en retiens
- Des tests unitaires verts ne prouvent pas que l'ensemble fonctionne : il faut une **exécution de bout en bout** dans le vrai outil.
- Un agent IA connaît une version d'un outil ; il faut vérifier le comportement de **la version installée**.

Prompt lié : [workflow-n8n](../prompts/workflow-n8n.md)
