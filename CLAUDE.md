# Règles du projet (pour Claude Code)

> Ce fichier est lu par Claude Code à chaque session. Complétez-le avec les conventions de votre groupe : plus il est précis, moins vous aurez à répéter les mêmes consignes.

## Le projet
- Agent : *une phrase sur ce que fait l'agent* (voir `fiche-agent.md`).
- Langue : français, pour les documents comme pour les commentaires du code.

## Où ranger quoi
- Le code va dans `src/`. Les diagrammes exportés vont dans `docs/`.
- Les instructions de l'agent sont dans `instructions.md`. Ne pas les recopier ailleurs : y faire référence.
- Chaque nouvelle exigence va dans `exigences.md`, avec son cas de test.

## Règles à respecter
- **Ne jamais écrire de clé, de mot de passe ou de jeton dans un fichier du dépôt.** Les lire depuis `.env` (jamais commité). Ajouter le nom de toute nouvelle clé dans `.env.exemple`, sans sa valeur.
- Ne pas modifier `exigences.md` ni `tests.md` sans le dire dans le résumé de fin de tâche.
- Avant chaque commit : montrer le changement et attendre notre validation.
- Messages de commit en français, qui disent ce qui change et pourquoi. Exemple : « v2 : refuse les infos sur un autre client (piège du groupe B) ».
- Après une modification de l'agent, mettre à jour la section « Versions » de `fiche-agent.md`.

## En fin de séance
- Ajouter une entrée à `journal-de-bord.md` : ce qui a été fait, les décisions, ce qui reste.
