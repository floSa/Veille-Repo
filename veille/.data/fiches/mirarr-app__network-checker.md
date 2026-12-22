---
schema: 1
depot: mirarr-app/network-checker
source_readme_sha: c6a4dbbc2339f369
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# mirarr-app/network-checker

> **Boîte à outils réseau** pour Android, Windows et Linux, adaptée au filtrage internet en Iran.

## Le problème
Quand un réseau est filtré, on ignore quels domaines, DNS ou adresses de CDN restent joignables.
Tester à la main est long.

## Ce que ça fait vraiment
Elle teste des domaines, mesure la latence des DNS et cherche les adresses de bord Cloudflare ou Akamai accessibles.
Elle réécrit des configurations Vless avec d'autres adresses et génère des configurations Netlify.
Le scan de CDN pilote un binaire Xray embarqué, et les diagnostics sont prêts à analyser par une IA.

## Comment c'est branché
```mermaid
flowchart TD
  MD["main.dart"] --> HOME["features/home/home_screen.dart"]
  HOME --> EIP["edge_ip_checker_controller.dart"]
  HOME --> CDN["cdn_config_scan_controller.dart"]
  EIP --> ES["edge_ip_scanner.dart"]
  CDN --> CS["cdn_config_scanner.dart"]
  CS --> XP["xray_process_manager.dart"]
  XP --> AND["jniLibs libxray.so"]
```

## Essayer
Télécharger la version Android, Windows ou Linux. Sous Linux, pour un grand scan :
```bash
ulimit -S -c unlimited -d unlimited -f unlimited -i unlimited -l unlimited -m unlimited -n 65535 -q unlimited -s unlimited -t unlimited -u 65535 -v unlimited -x unlimited
```

## Coût et pièges
Gratuit, sous GPL-3.0. Le scan CDN demande sa propre configuration JSON Xray.
Lancer des scans d'adresses peut contrevenir aux règles locales ou de l'opérateur.

## Ce que ce n'est pas
Ce n'est pas un VPN : elle diagnostique et prépare des configurations.
Elle vise un contexte réseau précis, pas la supervision d'entreprise.

## Alternatives
Aucune présentée comme remplacement ; DNS-XS et d'autres outils ne sont cités que comme inspirations.

## Pour toi
À ignorer, car l'usage répond au filtrage en Iran et n'apporte rien à un travail data ou MLOps.

