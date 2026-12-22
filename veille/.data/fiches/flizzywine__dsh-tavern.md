---
schema: 1
depot: flizzywine/dsh-tavern
source_readme_sha: c8950c6033927bcc
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [clé d'API, service tiers, Node]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# flizzywine/dsh-tavern

> **Jeu de rôle par agents** sur DeepSeek Harness, compatible avec les cartes SillyTavern.

## Le problème
Dans SillyTavern, un seul appel doit écrire le texte, mettre à jour les variables et proposer des choix. La mise en forme casse et tout se régénère.

## Ce que ça fait vraiment
Un modèle de premier plan écrit le texte, un agent de fond règle les variables et les candidats, avec reprise par étape. Mémoire consultée à la demande dans le texte complet. Édition des cartes par conversation. Importe cartes, lorebooks et préréglages.

## Comment c'est branché
```mermaid
flowchart TD
  I["install.sh"] --> B["bin/"]
  B --> S["tavern-plugin/src"]
  S --> L["tavern-plugin/lib"]
  L --> PR["tavern-plugin/prompts"]
  PS["presets/tavern"] --> S
  PA["patches/"] --> S
```

## Essayer
```sh
curl -fsSL 'https://raw.githubusercontent.com/flizzywine/dsh-tavern/main/install.sh' -o /tmp/dsh-tavern-install.sh && DSH_TAVERN_HOST=cli sh /tmp/dsh-tavern-install.sh
dsh-tavern start
```

## Coût et pièges
Node 22.19+, pnpm et une clé de modèle. Le port exposé permet l'exécution de code à distance : rester sur `127.0.0.1` ou un VPN. Ne pas installer depuis npm. Les vitesses et taux de cache annoncés viennent de l'auteur.

## Ce que ce n'est pas
Pas un plugin DSH ordinaire : le projet modifie fortement son hôte. Les plugins SillyTavern ne s'installent pas. Documentation en chinois.

## Alternatives
- SillyTavern : écosystème plus large et plugins tiers.

## Pour toi
Surveiller pour son architecture à deux agents et sa mémoire consultée à la demande, idées réutilisables ; le produit reste un jeu.

