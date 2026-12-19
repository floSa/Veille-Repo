---
schema: 1
depot: NextAgentX/qoder-trae-workbuddy-switch
source_readme_sha: 7affdd9cee6ed2b4
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# NextAgentX/qoder-trae-workbuddy-switch

> Gestionnaire local multi-comptes pour WorkBuddy, CodeBuddy, TraeWork et Qoder, avec passerelle de quotas compatible OpenAI.

## Le problème
Jongler entre plusieurs comptes de ces IDE d'IA oblige à se déconnecter et reconnecter à la main.

## Ce que ça fait vraiment
Bascule de compte en un clic avec sauvegarde préalable, sur six périmètres (3 produits, versions Chine et internationale). Check-in automatique, statistiques de tokens et crédits, synchronisation de sessions. Expose les quotas via une passerelle OpenAI et Anthropic locale.

## Comment c'est branché
Mermaid d'après le diagramme fourni, simplifié.

```mermaid
flowchart LR
    S["Produits WorkBuddy Trae Qoder"] --> A["Base de comptes"]
    A --> U["Usage"]
    A --> X["Sessions"]
    U --> G["Passerelle compatible OpenAI"]
    G --> O["Cursor Claude Code OpenWebUI"]
```

## Essayer
```bash
npm install
npm run build
cargo build --release -p buddy-switch-server
./target/release/buddy-switch
```

## Coût et pièges
Licence PolyForm Noncommercial : aucun usage commercial. Écrit dans les fichiers d'authentification des clients. Partager des quotas via passerelle peut enfreindre les conditions des services.

## Ce que ce n'est pas
Pas officiel, ni maintenu sous engagement. Version Docker : serveur sans bascule de client.

## Alternatives
Aucune alternative nommée ; deux projets sont cités comme inspirations (workbuddy-switch, workbuddy2api).

## Pour toi
À ignorer : outil de bidouille de comptes, interdit en usage pro, et rien d'utile pour un pipeline data ou MLOps.

