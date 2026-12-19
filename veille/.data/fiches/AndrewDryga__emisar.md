---
schema: 1
depot: AndrewDryga/emisar
source_readme_sha: 0e5893152535a7f5
ecrite_le: 2026-12-19
nature: service
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, dépend d'un SaaS]
verdict: surveiller
---

# AndrewDryga/emisar

> Passerelle CLI ou MCP qui donne à des agents IA des actions bornées sur des serveurs Linux.

## Le problème
Donner un shell de production à un agent est dangereux. Sans garde-fou, impossible de dire ce qu'il peut lancer ni de tracer ce qu'il a fait.

## Ce que ça fait vraiment
Un petit exécuteur installé sur l'hôte se connecte en sortie vers le plan de contrôle emisar. L'agent ne demande que des actions déclarées dans des « packs » (exécutable, arguments typés, risque, limites). Une politique décide : exécution automatique, approbation ou refus. La sortie est expurgée et chaque tentative est journalisée.

## Comment c'est branché
```mermaid
flowchart TD
    A["Client IA : CLI ou MCP"] --> B["Plan de contrôle emisar : portal"]
    B --> C["Politique et approbation"]
    C --> D["Runner Go sortant"]
    D --> E["Vérification du hash du pack"]
    E --> F["Commande déclarée sur l'hôte"]
    D --> G["Journal JSONL chaîné"]
```

## Essayer
```bash
curl -fsSL https://emisar.dev/install.sh \
  | sudo EMISAR_ENROLLMENT_KEY=emkey-enroll-... bash
./run bootstrap
coop build
coop run -- ./run setup
```

## Coût et pièges
Il faut un compte emisar (la clé d'enrôlement vient de la console) et un hôte Linux avec systemd et sudo. Le runner exécute les actions avec les droits de son utilisateur système, sans isolation.

## Ce que ce n'est pas
Pas un bac à sable : les actions destructrices autorisées ont de vrais effets. Le pack `shell` (staging seulement) est une exception à ne pas installer en production. Le plan de contrôle est un service hébergé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : l'idée de borner un agent par actions typées et audit est solide pour du MLOps, mais le dépôt a sept mois, un seul auteur et une licence non identifiée.

