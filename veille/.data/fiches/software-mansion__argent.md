---
schema: 1
depot: software-mansion/argent
source_readme_sha: 4185bb366db0f3ba
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [télémétrie]
verdict: surveiller
---

# software-mansion/argent

> Outil qui donne à un assistant IA le contrôle de simulateurs, émulateurs et applications Electron.

## Le problème
Un agent de code ne voit pas l'application qu'il modifie et ne peut ni toucher l'écran ni la profiler.

## Ce que ça fait vraiment
Il permet à l'agent de taper, glisser et saisir sur iOS, Android, téléviseurs et applications Electron.
Il enregistre des parcours rejouables, compare des captures et profile les rendus et le CPU.
Il lit journaux, réseau et arbres de composants.
Il construit et lance les applications React Native.

## Comment c'est branché
```mermaid
flowchart TD
  inst["argent-installer"] --> cli["argent-cli"]
  cli --> srv["tool-server"]
  mcp["server.json"] --> srv
  srv --> tel["telemetry"]
  e2e["scripts/e2e-full"] --> srv
```

## Essayer
```bash
npx @swmansion/argent@latest init
argent telemetry disable
```

## Coût et pièges
Gratuit sous Apache-2.0 ; la télémétrie est active par défaut. Il faut les simulateurs ou appareils, et un assistant qui peut être payant.

## Ce que ce n'est pas
Pas un agent autonome ni un émulateur.
Utile seulement si tu développes des interfaces mobiles, TV ou Electron.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : bon exemple d'outillage pour agents avec vérification visuelle, mais utile surtout au développement mobile.

