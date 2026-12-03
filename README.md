# abrege-frere

Skill Claude Code qui résume le dernier message de Claude en 15 lignes maximum, en gardant les points clés et les commandes importantes.

## Installation

Copie le dossier `abrege-frere` dans le dossier des skills de Claude Code.

Pour tous tes projets (Windows, PowerShell) :

```powershell
Copy-Item -Recurse abrege-frere "$env:USERPROFILE\.claude\skills\"
```

Pour tous tes projets (macOS / Linux) :

```bash
cp -r abrege-frere ~/.claude/skills/
```

Pour un seul projet : copie-le dans `.claude/skills/` à la racine du projet.

## Utilisation

Après une réponse de Claude trop longue, tape :

```
/abrege-frere
```

Le skill ne se déclenche que si tu le tapes toi-même (`disable-model-invocation: true`).
