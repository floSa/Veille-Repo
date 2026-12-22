---
schema: 1
depot: amnezia-vpn/amnezia-client
source_readme_sha: 2962d7a8c6b6251c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# amnezia-vpn/amnezia-client

> **Client VPN** qui installe et pilote son propre serveur, avec protocoles à trafic masqué.

## Le problème
Monter un VPN personnel demande de configurer serveur, conteneurs et clients à la main.

## Ce que ça fait vraiment
On donne IP, identifiant SSH et mot de passe : il installe des conteneurs Docker sur le serveur.
Il gère OpenVPN, WireGuard, IKEv2, AmneziaWG, XRay et Shadowsocks.
Le tunnel fractionné choisit sites ou applications, et un abonnement payant existe.

## Comment c'est branché
```mermaid
flowchart TD
  UI["installUiController.cpp"] --> IC["installController.cpp"]
  IC --> SSH["sshSession.cpp"]
  SSH --> SRV["Serveur utilisateur"]
  CC["connectionController.cpp"] --> CFG["containerConfig.h"]
  CC --> AWG["awgProtocol.cpp"]
  CC --> XR["xrayProtocol.cpp"]
```

## Essayer
```bash
git submodule update --init --recursive
deploy/build.sh
```

## Coût et pièges
Il faut un serveur à soi, payé à part, ou l'offre Premium.
La compilation demande CMake, Qt 6.10 ou plus et Conan. Confier un mot de passe SSH root mérite prudence.

## Ce que ce n'est pas
Pas un fournisseur de serveurs gratuit.
Le VPN n'assure pas l'anonymat à lui seul.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile pour sécuriser l'accès à une machine distante, sans rôle dans un pipeline data.

