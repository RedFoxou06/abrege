# Abrège frère

Plugin Claude Code qui ajoute un skill pour résumer le dernier message de Claude en 15 lignes maximum. Le résumé garde les points clés (conclusions, décisions, résultats, erreurs, étapes à suivre), recopie telles quelles les commandes importantes et conserve les chemins de fichiers et les chiffres qui comptent. Il est écrit dans la langue du message d'origine, sans rien inventer.

Pratique quand Claude vient de répondre par un long pavé et que tu veux juste l'essentiel.

## Installation

Depuis la marketplace de ce dépôt :

```
/plugin marketplace add RedFoxou06/abrege_frere
/plugin install abrege-frere@abrege-frere-marketplace
```

Ou, sans plugin, copie le dossier `skills/abrege-frere` dans `~/.claude/skills/` (tous tes projets) ou dans `.claude/skills/` d'un projet.

## Utilisation

Après une réponse de Claude, tape la commande du skill :

```
/abrege-frere:abrege-frere
```

Si tu as copié le skill à la main dans `~/.claude/skills/` au lieu d'installer le plugin, la commande est simplement `/abrege-frere`.

Le skill ne se déclenche que lorsque tu le lances toi-même : Claude ne l'appelle jamais de sa propre initiative.

## Exemples

1. **Après une longue explication.** Tu demandes à Claude « Explique-moi comment fonctionne Git rebase », il répond sur plusieurs écrans. Tu tapes `/abrege-frere:abrege-frere` et obtiens les idées essentielles en quelques puces.
2. **Après un tutoriel plein de commandes.** Claude te détaille l'installation d'un projet Python (environnement virtuel, dépendances, tests, déploiement). Le résumé garde les étapes clés et recopie à l'identique les commandes à lancer, comme `python -m venv .venv` ou `pip install -e ".[dev]"`.
3. **Après un travail sur ton code.** Claude vient de modifier plusieurs fichiers et de lancer des vérifications. Le résumé indique ce qui a été fait, les fichiers touchés, les erreurs éventuelles et, si Claude attendait une décision de ta part, termine par une ligne **À toi :** qui reformule la question.

## Support

Un bug, une question ou une faille de sécurité à signaler ? Ouvre une issue sur [github.com/RedFoxou06/abrege_frere/issues](https://github.com/RedFoxou06/abrege_frere/issues).

## Données et confidentialité

Le skill se compose uniquement d'instructions en texte. Il n'utilise aucun outil, aucun serveur MCP, aucun hook et aucun script. Il ne lit aucun fichier, n'envoie aucune donnée vers un service externe et ne conserve rien : il travaille seulement sur la conversation en cours, déjà présente dans le contexte de Claude.

## Licence

MIT, voir [LICENSE](LICENSE).
