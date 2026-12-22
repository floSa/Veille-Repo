---
schema: 1
depot: fastrepl/anarlog
source_readme_sha: 08b754c64603a875
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# fastrepl/anarlog

> **Bloc-notes de réunion local** avec transcription et résumés IA, sans robot dans l'appel.

## Le problème
Les preneurs de notes IA envoient un robot dans la réunion et les conversations dans leur cloud.
Difficile à faire passer en revue de sécurité.

## Ce que ça fait vraiment
Capte l'audio de l'appareil et transcrit sur place ou chez un fournisseur choisi.
Garde sessions, notes et transcriptions dans SQLite, les enregistrements en fichiers.
Résumés et chat via modèle local (Ollama, LM Studio), clé personnelle ou offre hébergée.
Fournit aussi une CLI avec serveur MCP, et exporte en Markdown.

## Comment c'est branché
```mermaid
flowchart TD
  AD["apps/desktop"] --> CR["crates : audio, transcription, stockage"]
  AM["apps/mobile"] --> PK["packages : editor, ui, api-client"]
  AA["apps/api"] --> CR
  PK --> AA
  AA --> SB["supabase"]
  AP["skills/anarlog"] --> AA
```

## Essayer
```bash
bash scripts/setup-linux.sh
pnpm install --frozen-lockfile
pnpm dev:desktop
```

## Coût et pièges
Gratuit en local ; IA hébergée, CloudSync et composants entreprise sous licence commerciale.
Compiler demande Node 22, pnpm, Rust 1.94.0 et les dépendances Tauri.

## Ce que ce n'est pas
Pas entièrement local par défaut : cela dépend des fournisseurs choisis dans les réglages.
L'équipe développe désormais surtout char, un autre produit. Le dossier enterprise/ n'est pas MIT.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Surveiller : bon cas concret de transcription locale plus LLM interchangeable, mais l'attention de l'équipe est partie sur char.

