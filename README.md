# Nom de votre agent

> Une phrase : ce que fait l'agent, pour qui. Exemple : « Prépare les réponses aux demandes après-vente du Garage Atlantique, qu'un conseiller valide avant envoi. »

**Groupe** : prénom 1, prénom 2, prénom 3 · **Bloc 3, Batch 5 Product Builder IA, Agoriade**

## Ce qu'il y a dans ce dépôt

| Fichier | À quoi il sert | Quand le remplir |
|---|---|---|
| `README.md` | Cette page : présenter l'agent et comment le lancer | Au fil du projet |
| `CLAUDE.md` | Les règles que Claude Code suit quand il travaille dans ce dépôt | Dès le premier jour, puis à chaque nouvelle convention |
| `canvas.md` | Le canvas en 3 colonnes : le besoin, l'agent, la valeur et les risques | Au cadrage |
| `exigences.md` | Ce que l'agent doit faire, chaque exigence avec son cas de test | Au cadrage, puis à chaque bug trouvé |
| `fiche-agent.md` | La fiche de l'agent : mission, outils et droits, autonomie, modèle, tests, journal, versions | Au cadrage, puis à chaque version |
| `instructions.md` | Les instructions de l'agent, rédigées avec PRÉCIS | À chaque version |
| `tests.md` | Le journal des tests : demande, attendu, obtenu, verdict | À chaque série de tests |
| `journal-de-bord.md` | Ce que le groupe a fait, décidé, et ce qui reste | À la fin de chaque séance |
| `docs/` | BPMN et diagramme de séquence exportés, fiche de dépannage (`depannage.md`) | Dès qu'ils existent ; le dépannage dès le premier jour |
| `src/` | Le code : scripts, serveur MCP, workflows n8n exportés | Pendant la construction |
| `.env.exemple` | La liste des clés nécessaires, **sans leur valeur** | Dès qu'une clé est nécessaire |

## Lancer l'agent

1. Copier `.env.exemple` en `.env` et y mettre vos propres clés. **Le fichier `.env` n'est jamais commité** (il est dans `.gitignore`).
2. *À compléter : comment installer et lancer votre agent (commande, workflow n8n à importer, configuration du serveur MCP).*

## Checkpoint du mercredi 16 décembre

- [ ] Chaque membre a fait au moins un commit
- [ ] `README.md`, `CLAUDE.md`, `canvas.md`, `exigences.md`, `fiche-agent.md`, `journal-de-bord.md` remplis
- [ ] BPMN et diagramme de séquence exportés dans `docs/`
- [ ] Un agent qui traite un cas de bout en bout avec au moins 2 outils
- [ ] Un serveur MCP aux droits limités, avec un journal
- [ ] Aucun secret dans le dépôt (ni dans les fichiers, ni dans l'historique)
