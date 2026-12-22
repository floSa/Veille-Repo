---
schema: 1
depot: angristan/wireguard-install
source_readme_sha: c1706d1b2ada202e
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# angristan/wireguard-install

> **Script bash** qui installe un serveur VPN WireGuard sur Linux en répondant à quelques questions.

## Le problème
Configurer à la main clés, NAT, service et fichiers clients est répétitif et sujet à erreurs.

## Ce que ça fait vraiment
Installe le module et les outils WireGuard, configure le serveur avec NAT, IPv4 et IPv6.
Crée le service systemd et un fichier de configuration client.
Relancé, il ajoute ou retire des clients.
Il couvre Debian, Ubuntu, Fedora, Arch, Alpine et les dérivés RHEL.

## Comment c'est branché
```mermaid
flowchart TD
  wg["wireguard-install.sh"] --> pkg["module et outils WireGuard"]
  wg --> conf["configuration serveur et NAT"]
  wg --> sysd["service systemd"]
  wg --> client["fichier client"]
  conf --> sysd
```

## Essayer
```bash
curl -O https://raw.githubusercontent.com/angristan/wireguard-install/master/wireguard-install.sh
chmod +x wireguard-install.sh
./wireguard-install.sh
```

## Coût et pièges
Script gratuit ; le serveur se paie chez un hébergeur (à partir de 4 ou 5 dollars ou euros par mois selon le README).
Il modifie le système avec les droits d'administrateur : le lire avant de l'exécuter.

## Ce que ce n'est pas
Pas un service VPN ni une interface de gestion.
Il fait passer tout le trafic du client par le serveur ; ce n'est pas un réseau maillé.

## Alternatives
- openvpn-install : du même auteur, si WireGuard ne convient pas à l'environnement.

## Pour toi
Pratique pour atteindre à distance un serveur GPU personnel sans exposer ses ports ; en entreprise, suivre plutôt l'infrastructure existante.

