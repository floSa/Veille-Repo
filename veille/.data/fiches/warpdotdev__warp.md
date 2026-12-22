---
schema: 1
depot: warpdotdev/warp
source_readme_sha: 9fad485973685dd8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: surveiller
---

# warpdotdev/warp

> **Un environnement de développement agentique né d'un terminal, avec agent intégré ou externe.**

## Le problème
Piloter un agent de code dans un terminal classique mélange sorties, fichiers modifiés et historique.
Passer d'un agent à l'autre demande de jongler entre plusieurs outils.

## Ce que ça fait vraiment
L'utilisateur saisit une demande dans le terminal ; un contrôleur enregistre la conversation et déclenche des actions.
Celles-ci lancent des agents (intégré, Claude Code, Codex, Gemini CLI), des outils MCP ou des éditions de fichiers.
Les modifications acceptées sont écrites sur disque, avec des intégrations d'authentification et de serveur distant.

## Comment c'est branché
```mermaid
flowchart TD
  UI["block.rs"] --> CTRL["controller.rs"]
  CTRL --> HIST["history_model.rs"]
  CTRL --> EXEC["execute.rs"]
  EXEC --> SDK["runner.rs"]
  SDK --> HARN["harness/mod.rs"]
  EXEC --> MCP["mcp/manager.rs"]
  EXEC --> DIFF["diff_storage.rs"]
```

## Essayer
```bash
./script/bootstrap
./script/run
./script/presubmit
```
Sinon, télécharger l'application depuis le site du projet.

## Coût et pièges
Le README propose un accès anticipé et des crédits pour les Warp Factories : une partie de l'offre est commerciale, les tarifs ne sont pas documentés ici.
Le code est sous AGPL v3, sauf les crates d'interface `warpui_core` et `warpui`, sous MIT.

## Ce que ce n'est pas
Ce n'est pas un simple terminal, ni un modèle : les agents externes gardent leurs propres clés et factures.
Les Warp Factories présentées sont une infrastructure distincte, encore en accès anticipé.

## Alternatives
- Alacritty (alacritty/alacritty) : terminal sans agent, cité comme dépendance du projet.

## Pour toi
À surveiller : l'orchestration d'agents et le support MCP intéressent un profil IA, mais l'AGPL et la part hébergée demandent une vérification avant usage au travail.

