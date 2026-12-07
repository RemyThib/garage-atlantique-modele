# Code

Rangez ici les scripts, le serveur MCP et les workflows n8n exportés (fichiers `.json`).

Avant d'exporter un workflow n8n, vérifiez qu'il ne contient aucune clé : n8n stocke normalement les clés dans ses « credentials », pas dans le workflow, mais une clé collée directement dans un nœud HTTP part avec l'export.
