# aegis-triage

Plugin Claude Code pour trier la file de messages en attente d'Aegis (sain ou à signaler).

Il installe en une commande :

- le serveur MCP `aegis-triage`, qui lit la file et enregistre les étiquettes ;
- le skill `/aegis-triage:trier`, qui répartit le travail ;
- le sous-agent `trieur`, qui classe les messages.

## Prérequis

- [Claude Code](https://code.claude.com)
- Python 3
- Un token MCP personnel, à générer sur la page « MCP Triage » du site Aegis (accès accordé par un administrateur)

## Installation

La page « MCP Triage » du site affiche cette commande déjà remplie.

macOS et Linux :

```bash
claude plugin install aegis-triage --marketplace Kotbo-Bot/aegis-triage --config url=URL_AEGIS --config token=TON_TOKEN
```

Windows, où Python s'appelle souvent `python` :

```powershell
claude plugin install aegis-triage --marketplace Kotbo-Bot/aegis-triage --config url=URL_AEGIS --config token=TON_TOKEN --config python=python
```

Relance ensuite Claude Code.

## Utilisation

```
/aegis-triage:trier 200
/aegis-triage:trier tout
```

## Mise à jour et désinstallation

```bash
claude plugin marketplace update aegis
claude plugin update aegis-triage@aegis
claude plugin uninstall aegis-triage@aegis
```

## Token

Claude Code range le token avec ses identifiants. Ne le partage pas et ne le mets pas dans un dépôt. S'il a fuité, régénère-le sur la page « MCP Triage » : l'ancien cesse aussitôt de fonctionner.
