---
schema: 1
depot: osy/Jitterbug
source_readme_sha: b75b445aab63f7a3
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# osy/Jitterbug

> **Application iOS** lançant des apps avec débogueur depuis un autre appareil pour activer le JIT.

## Le problème
iOS interdit la compilation JIT aux applications hors contexte de débogage.

## Ce que ça fait vraiment
Elle utilise libimobiledevice et un appairage Wi-Fi pour lancer une app sur un second appareil.
Un tunnel VPN permet à un appareil de se déboguer lui-même.
L'outil `jitterbugpair` génère le fichier d'appairage sur ordinateur.

## Comment c'est branché
```mermaid
flowchart TD
  A["JitterbugApp.swift"] --> CV["ContentView.swift"]
  CV --> D["DeviceListView.swift"]
  D --> F["JBHostFinder.m"]
  F --> H["JBHostDevice.m"]
  PR["JitterbugPair/main.c"] --> P["PairingsView.swift"]
  T["PacketTunnelProvider.swift"] --> L["LauncherView.swift"]
```

## Essayer
```bash
git submodule update --init --recursive
meson build && cd build && ninja
```

## Coût et pièges
Installation par sideload, image développeur iOS à fournir. Le VPN exige un compte développeur payant ; Jitterbug Lite s'en passe.

## Ce que ce n'est pas
Pas un jailbreak ni une app de l'App Store. Dépôt archivé, dernier push en 2022 : les iOS récents peuvent ne pas marcher.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : abandonné et propre à iOS, aucun usage data.

