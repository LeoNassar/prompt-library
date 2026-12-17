# Écrire des tests

## Quand l'utiliser
Du code existe sans tests, ou je viens de faire générer du code et je veux le vérifier.

## Le prompt

```text
Écris des tests automatiques pour {{fonction, module ou route}}, avec {{framework de test du projet}}.

1. Commence par me lister les cas à tester, sans code :
   - le cas normal ;
   - les cas limites : valeurs vides, zéro, négatives, très grandes, pile sur un seuil,
     dates impossibles ou dans le futur, texte avec accents ou caractères spéciaux,
     doublons, données mal formées ;
   - les cas d'erreur : ce qui doit être refusé, et avec quel message ;
   - si c'est concerné : droits d'accès, double clic ou double envoi, accès simultanés.
2. Écris ensuite les tests. Chaque test vérifie une seule chose et porte un nom qui la décrit.
3. Ne modifie pas le code testé. Si un test révèle un bug, signale-le au lieu de corriger.
4. Lance les tests et montre le vrai résultat.
```

## Pourquoi il est écrit ainsi
- **La liste avant le code** : je vois tout de suite si un cas important manque.
- **Les cas limites sont nommés** : sans ça, l'agent teste surtout le cas normal, qui marche déjà.
- **« Pile sur un seuil »** : c'est là que se cachent les erreurs `>` au lieu de `>=`.
- **Ne pas modifier le code testé** : sinon l'agent peut « arranger » le code pour que le test passe, et cacher un bug.

## Ce que je vérifie après
- Je casse volontairement le code (un `>=` changé en `>`) : un bon test doit échouer.
- Les tests ne dépendent pas de ma machine : ni chemin absolu, ni date du jour en dur, ni bibliothèque non déclarée.
- Les tests tournent dans la CI à chaque push.
