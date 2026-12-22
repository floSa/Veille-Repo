---
schema: 1
depot: tailscale/tailscale-android
source_readme_sha: e52460a3f909e3d4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: adopter
---

# tailscale/tailscale-android

> **Client Android de Tailscale pour rejoindre un réseau privé WireGuard depuis son téléphone.**

## Le problème
Atteindre ses machines à distance impose d'ouvrir des ports ou de gérer un VPN.
La configuration WireGuard à la main est fastidieuse.

## Ce que ça fait vraiment
Une interface Kotlin Compose pilote un backend Go compilé avec gomobile.
Un service Android crée le tunnel VPN et reçoit les changements d'état.
Des réglages de gestion de flotte (MDM) sont pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  ma["MainActivity.kt"] --> mv["MainView.kt"]
  mv --> vm["MainViewModel.kt"]
  vm --> la["localapi/Client.kt"]
  la --> lapi["libtailscale/localapi.go"]
  ma --> ipn["IPNService.kt"]
  ipn --> vb["VPNServiceBuilder.kt"]
  vb --> net["libtailscale/net.go"]
```

## Essayer
```bash
make docker-shell
make apk
make install
```

## Coût et pièges
L'application dépend du service Tailscale et d'un compte ; les tarifs ne sont pas donnés dans le README.
Compiler demande Go et le SDK Android ; les APK F-Droid ne sont pas vérifiés par l'éditeur.

## Ce que ce n'est pas
Ce n'est pas un VPN de confidentialité grand public.
Ce dépôt ne contient pas le service hébergé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter depuis le Play Store pour joindre ta machine GPU ou tes notebooks à distance ; compiler le dépôt n'est pas nécessaire.

