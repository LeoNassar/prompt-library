# Corriger un bug

## Quand l'utiliser
Un utilisateur signale un problème, ou un test échoue.

## Le prompt

```text
Bug signalé : {{ce que l'utilisateur voit, avec les étapes pour le reproduire}}
Comportement attendu : {{ce qui devrait se passer}}
Informations utiles : {{message d'erreur, capture, données concernées, depuis quand}}

Procède dans cet ordre, et arrête-toi après l'étape 2 pour me montrer ton diagnostic :
1. Reproduis le bug : écris d'abord un test automatique qui échoue à cause de lui.
   Lance-le et montre-moi qu'il échoue.
2. Trouve la cause réelle (pas seulement le symptôme). Explique-la en citant le code
   (chemin:ligne) et dis pourquoi le bug n'a pas été vu avant.
3. Propose la correction la plus petite possible. Ne touche pas au reste du code.
4. Lance le nouveau test, puis toute la suite de tests. Donne le vrai résultat.
5. Dis-moi si le même problème peut exister ailleurs dans le code.
```

## Pourquoi il est écrit ainsi
- **Un test qui échoue d'abord** prouve qu'on a compris le bug et qu'il ne reviendra pas sans qu'on le voie.
- **S'arrêter après le diagnostic** : je valide la cause avant de laisser l'agent modifier le code. Sinon, il corrige parfois le symptôme et cache le vrai problème.
- **La plus petite correction** : un agent « en profite » souvent pour réécrire autour, ce qui crée de nouveaux bugs.
- **Toute la suite de tests** : une correction peut en casser une autre.
- **« Ailleurs dans le code »** : un même mauvais réflexe est souvent copié à plusieurs endroits.

## Ce que je vérifie après
- Le test échouait bien **avant** la correction (sinon il ne teste rien).
- La correction est lisible et je sais l'expliquer.
- J'écris dans le message de commit la cause, pas seulement « fix bug ».

Exemple réel : [un test qui ne passait que sur ma machine](../exemples/01-test-qui-ne-passait-que-sur-ma-machine.md).
