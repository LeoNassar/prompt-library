# Relire du code généré par l'IA

## Quand l'utiliser
Avant d'accepter un changement fait par un agent, surtout s'il touche aux données, aux montants ou aux accès. Je l'utilise aussi pour faire relire le code par un **autre** agent, ou par le même dans une nouvelle conversation.

## Le prompt

```text
Relis ce changement comme un relecteur exigeant. Tu n'as pas écrit ce code.

{{diff, ou liste des fichiers modifiés}}

Le but du changement : {{ce qu'il devait faire}}

Cherche uniquement de vrais problèmes, classés du plus grave au moins grave :
- Exactitude : le code fait-il vraiment ce qui est demandé ? Cas limites oubliés ?
- Données : montants en nombres à virgule, arrondis, dates et fuseaux, encodage, données écrasées.
- Sécurité : saisies non validées, SQL construit avec du texte, droits non vérifiés,
  secrets dans le code, données sensibles dans les logs.
- Affirmations fausses : messages, textes ou commentaires qui disent quelque chose
  que le code ne garantit pas.
- Fiabilité : erreurs avalées sans rien dire, double exécution, dépendance à ma machine.

Pour chaque problème : fichier:ligne, scénario concret qui le déclenche, correction proposée.
Si tu ne trouves rien de sérieux, dis-le simplement au lieu d'inventer des remarques.
```

## Pourquoi il est écrit ainsi
- **« Tu n'as pas écrit ce code »** : un agent juge ce qu'il vient d'écrire avec indulgence. Une nouvelle conversation, ou un autre outil, relit mieux.
- **Un scénario concret par problème** sépare les vrais bugs des remarques de style.
- **« Affirmations fausses »** : un texte généré peut promettre ce que le code ne fait pas. Voir l'exemple ci-dessous.
- **« Dis-le simplement »** : sinon l'agent invente des remarques pour paraître utile.

## Ce que je vérifie après
- Je ne corrige que ce que je comprends. Une remarque que je ne sais pas expliquer, je la creuse d'abord.
- Je regarde aussi la **sortie réelle** (rapport, PDF, e-mail, écran), pas seulement le code.

Exemple réel : [une relance qui mentait au client](../exemples/02-une-relance-qui-mentait-au-client.md).
