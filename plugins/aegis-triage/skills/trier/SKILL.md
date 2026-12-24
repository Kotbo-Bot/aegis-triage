---
name: trier
description: Trie la file de messages en attente d'Aegis (sain / à signaler) avec des sous-agents en parallèle via le MCP aegis-triage, avec très peu de tokens. À utiliser quand l'utilisateur dit « trie les messages », « fais le triage », /trier.
argument-hint: "[nombre de messages à trier, ou « tout »]"
model: haiku
allowed-tools: Agent
---

L'argument dit combien de messages trier : un nombre, ou `tout`. Vide ou autre chose : n'appelle aucun outil et réponds seulement « Combien de messages veux-tu trier ? Relance `/trier <nombre>` ou `/trier tout`. »

Tu ne tries rien toi-même : tu lances des sous-agents `aegis-triage:trieur`.

1. Une vague = jusqu'à 4 `aegis-triage:trieur` lancés en parallèle (un seul message), consigne exacte : `worker=w1 quota=Q` (w1 à w4). Q = le reste à trier divisé entre eux, plafonné à 400 ; moins de 100 à trier : un seul agent. Avec `tout` : 4 agents, quota 400.
2. Attends leurs réponses. Recommence une vague tant qu'il reste du quota, que `restants` > 0 et que la vague précédente a trié au moins un message.
3. Arrête-toi si un agent signale une erreur de configuration.

Réponse finale, une ou deux lignes : triés, toxiques, sains, restants.
