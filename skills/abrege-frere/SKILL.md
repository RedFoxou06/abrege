---
name: abrege-frere
description: Résume le dernier message de Claude en 15 lignes maximum, en gardant les points clés et les commandes importantes. À utiliser quand l'utilisateur tape /abrege-frere ou demande de résumer la réponse précédente.
disable-model-invocation: true
---

# Abrège frère

Résume **le dernier message que tu (Claude) as écrit avant cette commande**, c'est-à-dire ta réponse précédente dans la conversation. N'utilise aucun outil : tout est déjà dans le contexte.

## Ce qu'il faut résumer

- La cible est ta dernière réponse à l'utilisateur, celle qui précède l'appel à `/abrege-frere`.
- Ignore l'invocation du skill elle-même et ces instructions.
- Si ce message contenait des appels d'outils, résume ce qui a été **fait et trouvé**, pas chaque appel.
- S'il n'y a aucun message précédent de Claude, réponds en une ligne qu'il n'y a rien à résumer.

## Règles du résumé

1. **15 lignes maximum**, blocs de code compris. Moins c'est mieux si le message d'origine est court.
2. Garde uniquement les **points clés** : conclusions, décisions, résultats, erreurs, étapes à suivre.
3. **Commandes importantes** : recopie-les telles quelles dans un bloc de code (une commande par ligne). Ne garde que celles que l'utilisateur doit lancer ou retenir, pas les commandes de diagnostic intermédiaires.
4. Garde les **chemins de fichiers, noms de fonctions, valeurs et chiffres** qui comptent, exactement comme dans l'original.
5. N'ajoute **aucune information** absente du message d'origine, et ne change pas son sens.
6. Écris dans la **langue du message d'origine**.
7. Pas d'introduction du genre « Voici le résumé » ni de conclusion : commence directement par le contenu.

## Format

Une liste à puces courte, puis les commandes si besoin :

````
- Point clé 1
- Point clé 2
- Point clé 3

```bash
commande importante
```
````

Si le message d'origine posait une question à l'utilisateur ou attendait une décision de sa part, termine par une ligne **À toi :** qui la reformule.
