# Une relance qui mentait au client

**Projet :** [facto-relances-n8n](https://github.com/LeoNassar/facto-relances-n8n), workflow n8n de relance des factures impayées
**Garde-fou :** le test dans [`tests/test-analyser.js`](https://github.com/LeoNassar/facto-relances-n8n/blob/main/tests/test-analyser.js)

## Ce qui s'est passé
Le workflow classe les factures impayées en 3 niveaux selon leur retard (30, 45 et 60 jours) et prépare un message de relance pour chacune. Le code des messages a été généré par un agent IA (Claude Code). Tous les tests passaient et l'exécution dans n8n réussissait.

C'est la **relecture du rapport produit**, lu comme le client le lirait, qui a montré que les messages de niveau 2 et 3 commençaient ainsi :

> Malgré notre précédente relance, la facture FAC-2026-00101 […] reste impayée.

## Pourquoi c'est un vrai bug
Le workflow ne garde **aucun historique des envois**. Il calcule seulement le retard depuis la date de facture. La première fois qu'il tourne, une facture vieille de 93 jours passe directement au niveau 3, et le message affirme au client une relance qui n'a jamais eu lieu. C'est faux, et ça peut braquer un client.

Un second défaut est apparu au même endroit : pour un paiement partiel, le message disait « reste impayée », puis « nous avons bien reçu un premier règlement ». Les deux phrases se contredisaient.

Aucun test ne pouvait le voir : les tests vérifiaient les **calculs** (niveaux, montants, dates), pas ce que le **texte** affirmait.

## La correction
Le message dit seulement ce que le workflow sait vraiment :

> À ce jour, la facture FAC-2026-00101 […], émise il y a 93 jours, n'est toujours pas entièrement réglée.

Un test vérifie maintenant que plus aucun message ne parle d'une relance précédente ni n'emploie « impayée » :

```js
for (const r of resultat) {
  assert.doesNotMatch(r.message, /précédente relance|déjà relancé/i);
  assert.doesNotMatch(r.message, /impayée/i);
}
```

## Ce que j'en retiens
- Un code peut être **juste sur les chiffres et faux dans ce qu'il affirme**. Les textes générés doivent être relus comme des données.
- Je relis toujours la **sortie réelle** (rapport, e-mail, PDF), pas seulement le code et les tests.
- Pour chaque phrase envoyée à un client, je me demande : « le programme le sait-il vraiment ? »

Prompt lié : [relire-du-code-genere](../prompts/relire-du-code-genere.md)
