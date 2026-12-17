# Transformer un cahier des charges en tâches

## Quand l'utiliser
Un service me donne un besoin (cahier des charges, e-mail, notes de réunion) et je dois en faire une application ou une évolution.

## Le prompt

```text
Voici un besoin exprimé par {{service / utilisateur}} :

"""
{{cahier des charges ou description du besoin}}
"""

Contexte technique : {{stack, application existante ou nouvelle, contraintes}}.

Ne code rien pour l'instant. Fais-moi :
1. Une reformulation du besoin en 5 lignes maximum, dans les mots de l'utilisateur.
2. Les questions à poser avant de commencer : ce qui est flou, contradictoire ou manquant
   (règles de calcul, droits d'accès, volumes, cas d'erreur, qui valide).
3. Le modèle de données envisagé (tables, champs, liens).
4. Un découpage en tâches de moins d'une demi-journée chacune, dans l'ordre.
   Pour chaque tâche : ce qui est livré, comment on vérifie que c'est fini (test, démonstration).
5. Les risques : données sensibles, intégrations (ERP, API, authentification), reprise de données.

Commence par la tâche la plus petite qui donne déjà quelque chose d'utilisable.
```

## Pourquoi il est écrit ainsi
- **Pas de code tout de suite** : coder un besoin mal compris coûte plus cher que de poser une question.
- **Reformuler dans les mots de l'utilisateur** permet de lui faire valider qu'on a compris.
- **Des tâches courtes avec un critère de fin** : chacune se demande à l'agent séparément et se vérifie.
- **Commencer petit** : une première version utilisable vite, pour avoir un retour rapide.

## Ce que je vérifie après
- J'envoie les questions et la reformulation au demandeur **avant** de coder.
- Je retire les tâches inutiles : l'agent a tendance à prévoir trop large.
- Chaque tâche devient une demande séparée à l'agent (voir [ajouter-une-fonctionnalite](ajouter-une-fonctionnalite.md)).
