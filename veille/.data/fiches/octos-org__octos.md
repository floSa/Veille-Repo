---
schema: 1
depot: octos-org/octos
source_readme_sha: 40bbb2e19d3110bf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: surveiller
---

# octos-org/octos

> **Noyau d'agent IA** en Rust, embarquable ou piloté par protocole, pour développeurs d'applications.

## Le problème
Construire un agent oblige à réécrire la boucle d'exécution, le contexte, la mémoire, les outils et la reprise après coupure. Les harnais existants sont souvent liés à une interface.

## Ce que ça fait vraiment
Des crates séparées couvrent agent, mémoire, modèles avec bascule de fournisseur, plugins et workflows. Le noyau s'embarque (Rust, ABI C, Python, Swift, Kotlin) ou s'héberge derrière OUP, un protocole JSON-RPC sur WebSocket ou stdio : sessions, approbations, compaction, sous-agents, objectifs.

## Comment c'est branché
```mermaid
flowchart TD
  DASH["dashboard - React"] --> CLI["octos-cli - hôte OUP"]
  SPEC["spécification OUP"] --> CLI
  CLI --> AG["octos-agent"]
  AG --> LLM["octos-llm"]
  AG --> RES["octos-research"]
  AG --> SK["app-skills"]
  DOCK["Dockerfile et compose.yml"] --> CLI
```

## Essayer
```bash
cargo build --release -p octos-agent
cargo build --release -p octos-ffi
```

## Coût et pièges
Fournisseurs de modèles à apporter, donc facture à votre charge. Compilation Rust ; la compétence PPTX exige Python et LibreOffice à part. RISC-V non vérifié. Plusieurs méthodes dépendent du transport et des fonctions négociées.

## Ce que ce n'est pas
Ce n'est pas un assistant de code prêt à l'emploi : pour cela, Octoscode ou Octoscode Web. Annuler un tour de conversation n'annule pas les changements sur disque. Projet jeune (mars 2026) au moteur de pipeline récemment retiré.

## Alternatives
Aucune concurrente comparée dans le README.

## Pour toi
À surveiller : un harnais d'agent avec protocole de supervision intéresse un ingénieur IA, mais la jeunesse du projet et le coût d'intégration Rust appellent à attendre.

