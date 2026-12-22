---
schema: 1
depot: ValdikSS/GoodbyeDPI
source_readme_sha: 0edac0b8322b7f18
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ValdikSS/GoodbyeDPI

> **Utilitaire Windows** contre la censure par inspection de paquets, pour internautes de réseaux filtrés.

## Le problème
Certains fournisseurs d'accès bloquent des sites en inspectant le trafic.
Le navigateur seul ne peut rien contre ces coupures.

## Ce que ça fait vraiment
Intercepte les paquets avec le pilote WinDivert et les modifie avant envoi.
Contre l'inspection passive, il bloque les redirections et les réponses forgées.
Contre l'inspection active, il fragmente les paquets TCP, altère des en-têtes HTTP ou envoie de faux paquets.
Peut rediriger le DNS vers un résolveur sur port non standard et tourner en service Windows.

## Comment c'est branché
```mermaid
flowchart TD
  W["WinDivert"] --> M["goodbyedpi.c"]
  M --> D["dnsredir.c"]
  M --> F["fakepackets.c"]
  M --> H["blackwhitelist.c"]
  M --> T["ttltrack.c"]
  S["service.c"] --> M
```

## Essayer
```bash
goodbyedpi.exe
make CPREFIX=x86_64-w64-mingw32- BIT64=1 WINDIVERTHEADERS=/path/to/windivert/include WINDIVERTLIBS=/path/to/windivert/amd64
```

## Coût et pièges
Windows 7 à 11 avec droits administrateur et pilote noyau. Les scripts par défaut envoient le DNS vers Yandex.
Vérifier que la loi locale autorise le contournement.

## Ce que ce n'est pas
Pas un VPN : ni chiffrement ni anonymat.
Pas efficace partout, et l'ajout d'espaces dans les requêtes peut casser certains sites.

## Alternatives
- zapret : couvre aussi macOS et Linux.
- PowerTunnel : multiplateforme, avec version Android.
- ByeDPI : fonctionne sur Android sans root.

## Pour toi
À ignorer : outil réseau pour Windows, sans lien avec un flux data ou MLOps.

