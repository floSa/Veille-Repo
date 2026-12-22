---
schema: 1
depot: celzero/rethink-app
source_readme_sha: dfc85f6e04e891f4
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# celzero/rethink-app

> **Pare-feu, DNS chiffré et VPN** multi-tunnels pour Android, sans accès root.

## Le problème
Les applications Android communiquent sans que l'utilisateur voie avec qui.
Bloquer par application ou chiffrer le DNS demande plusieurs outils.

## Ce que ça fait vraiment
Capture le trafic par VPN local, coupe l'accès réseau par application, domaine ou IP, selon l'état de l'écran ou du réseau.
Résout en DoH, DoT, ODoH ou DNSCrypt avec listes de blocage.
Route des applications vers WireGuard, SOCKS5 ou HTTP CONNECT.
Journalise les connexions.

## Comment c'est branché
```mermaid
flowchart TD
  V["BraveVPNService.kt"] --> T["TunFlowManager.kt"]
  T --> F["FirewallManager.kt"]
  T --> D["TunDnsManager.kt"]
  T --> P["ProxyManager.kt"]
  D --> L["DnsLogTracker.kt"]
  L --> DB["LogDatabase.kt"]
```

## Essayer
Aucune commande : installer depuis F-Droid, Google Play ou Obtainium.

## Coût et pièges
Gratuit, Apache-2.0 ; le réseau relais RPN est payant à partir de 1,75 $/mois.
Le résolveur par défaut est celui de Rethink, à changer au besoin.

## Ce que ce n'est pas
Ni outil d'anonymat, ni antivirus, ni pare-feu classique.
Le suivi par application et des requêtes DNS est approximatif sur les anciens Android.

## Alternatives
non documenté dans le README.

## Pour toi
À surveiller à titre personnel pour contrôler ce que ton téléphone envoie ; sans lien direct avec la data.

