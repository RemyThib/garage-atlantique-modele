# Diagramme de séquence

> GitHub affiche directement ce diagramme. Remplacez l'exemple par les échanges de votre agent. Éditeur en ligne pour tester : mermaid.live

```mermaid
sequenceDiagram
    actor Client
    participant Agent
    participant Stock as Outil stock
    actor Conseiller
    Client->>Agent: Demande (pièce + rendez-vous)
    Agent->>Stock: chercher_piece("plaquettes", "Yaris")
    Stock-->>Agent: 4 en stock, 89 €
    Agent->>Conseiller: Proposition de réponse
    Conseiller-->>Client: Réponse validée
```

Exportez aussi le BPMN dans ce dossier (`bpmn.png`).
