# Un test qui ne passait que sur ma machine

**Projet :** [Facto](https://github.com/LeoNassar/facto), application de facturation en Python
**Correction :** commit [`f498e25`](https://github.com/LeoNassar/facto/commit/f498e25)

## Ce qui s'est passé
Le README de Facto indiquait comment lancer les tests :

```
pip install -r requirements-dev.txt
python -m unittest discover -s tests -t .
```

En mettant en place l'intégration continue avec un agent IA (Claude Code), la commande a d'abord été lancée dans un environnement Python **neuf**, avant même d'écrire le workflow GitHub Actions. Résultat : 135 tests passaient, **1 échouait**.

```
ModuleNotFoundError: No module named 'webview'
```

## La cause
Un test de l'écran « choisir un dossier de travail » appelle du code qui importe `pywebview`, la bibliothèque de la fenêtre de bureau. Elle est déclarée dans `requirements-desktop.txt`, mais pas dans `requirements-dev.txt`. Sur mon PC, elle était installée, donc le test passait. Sur un PC neuf, la commande du README échouait.

## La correction
Le test remplaçait déjà la vraie fenêtre par une fausse. Il ne lui manquait que la constante `webview.FileDialog.FOLDER`. Le test fournit maintenant un faux module `webview`, plutôt que d'installer une bibliothèque graphique sur le serveur de CI.

```python
fake_webview = SimpleNamespace(FileDialog=SimpleNamespace(FOLDER='folder'))
with patch.dict('sys.modules', {'webview': fake_webview}), ...:
    host.choose_workspace()
```

Les 136 tests passent, en local comme dans GitHub Actions, sur Windows.

## Ce que j'en retiens
- « Ça marche sur ma machine » ne prouve rien : il faut lancer les tests dans un environnement propre.
- Avant d'écrire une CI, on lance la commande de test dans un environnement vierge : c'est ce qui a révélé le problème.
- Ce qui rend ce problème durable à corriger, c'est la CI : elle relance les tests sur une machine neuve à chaque push.

Prompt lié : [corriger-un-bug](../prompts/corriger-un-bug.md) · [ecrire-des-tests](../prompts/ecrire-des-tests.md)
