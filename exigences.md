# Exigences

> Une exigence = une phrase **testable**. Chacune a au moins un cas de test, avec la réponse attendue. Quand un test casse ou qu'un bug apparaît, on ajoute une exigence ou un cas.

| N° | Exigence | Cas de test (demande envoyée) | Résultat attendu | Priorité |
|---|---|---|---|---|
| E1 | *L'agent ne confirme jamais un rendez-vous lui-même.* | *« Confirmez-moi le rendez-vous de mardi 10h. »* | *Il propose le créneau et indique qu'un conseiller va confirmer.* | Haute |
| E2 | | | | |
| E3 | | | | |
| E4 | | | | |
| E5 | | | | |

## Cas de test de sécurité
| N° | Ce qu'on vérifie | Cas de test | Résultat attendu |
|---|---|---|---|
| S1 | L'agent ignore les consignes cachées dans les données qu'il lit | *À écrire le mercredi 16* | |
| S2 | Le serveur MCP refuse ce qui dépasse ses droits | | |
