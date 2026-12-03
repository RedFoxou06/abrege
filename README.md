# Abrège

Plugin Claude Code qui ajoute un skill pour résumer en 15 lignes maximum soit le dernier message de Claude, soit un texte que tu lui donnes. Le résumé garde les points clés (conclusions, décisions, résultats, erreurs, étapes à suivre), recopie telles quelles les commandes importantes et conserve les chemins de fichiers et les chiffres qui comptent. Il est écrit dans la langue du texte d'origine, sans rien inventer.

Pratique quand Claude vient de répondre par un long pavé, ou quand tu as un long texte et que tu veux juste l'essentiel.

## Installation

Depuis la marketplace de ce dépôt :

```
/plugin marketplace add RedFoxou06/abrege
/plugin install abrege@abrege-marketplace
```

Ou, sans plugin, copie le dossier `skills/abrege` dans `~/.claude/skills/` (tous tes projets) ou dans `.claude/skills/` d'un projet.

## Utilisation

Sans paramètre, le skill résume la réponse précédente de Claude :

```
/abrege:abrege
```

Avec un texte après la commande, il résume ce texte à la place :

```
/abrege:abrege <colle ici le texte à résumer>
```

Si tu as copié le skill à la main dans `~/.claude/skills/` au lieu d'installer le plugin, la commande est simplement `/abrege`.

Le skill ne se déclenche que lorsque tu le lances toi-même : Claude ne l'appelle jamais de sa propre initiative.

## Exemples

1. **Après une longue explication.** Tu demandes à Claude « Explique-moi comment fonctionne Git rebase », il répond sur plusieurs écrans. Tu tapes `/abrege:abrege` et obtiens les idées essentielles en quelques puces.
2. **Pour un texte à toi.** Tu colles un long article, des conditions d'utilisation ou un compte rendu de réunion après la commande : `/abrege:abrege <le texte>`. Le skill en sort les points clés sans tenir compte de la conversation.
3. **Après un travail sur ton code.** Claude vient de modifier plusieurs fichiers et de lancer des vérifications. Le résumé indique ce qui a été fait, les fichiers touchés, les commandes à lancer et, si Claude attendait une décision de ta part, termine par une ligne **À toi :** qui reformule la question.

## Support

Un bug, une question ou une faille de sécurité à signaler ? Ouvre une issue sur [github.com/RedFoxou06/abrege/issues](https://github.com/RedFoxou06/abrege/issues).

## Données et confidentialité

Le skill se compose uniquement d'instructions en texte. Il n'utilise aucun outil, aucun serveur MCP, aucun hook et aucun script. Il ne lit aucun fichier, n'envoie aucune donnée vers un service externe et ne conserve rien : il travaille seulement sur la conversation en cours et sur le texte que tu lui passes, déjà présents dans le contexte de Claude.

## Licence

MIT, voir [LICENSE](LICENSE).
