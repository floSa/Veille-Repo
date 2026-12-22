---
schema: 1
depot: adrienverge/openfortivpn
source_readme_sha: a67014eb66b89fac
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# adrienverge/openfortivpn

> Client VPN en ligne de commande compatible Fortinet, pour Linux, macOS et BSD.

## Le problème
Se connecter à un VPN Fortinet sans le client propriétaire, surtout sur un serveur Linux.

## Ce que ça fait vraiment
Authentifie auprès de la passerelle en TLS, puis lance `pppd` et relaie le trafic PPP.
Configure routes et DNS, avec options pour les désactiver.
Gère certificat, carte à puce, SAML et saisie du mot de passe par pinentry.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config.c"] --> MAIN["main.c"]
  MAIN --> HTTP["http.c"]
  SAML["http_server.c"] --> HTTP
  MAIN --> TUN["tunnel.c"]
  TUN --> HDLC["hdlc.c"]
  TUN --> IO["io.c"]
  TUN --> IP["ipv4.c"]
```

## Essayer
```bash
man openfortivpn
openfortivpn vpn-gateway:8443 --username=foo
openfortivpn vpn-gateway:8443 --saml-login
```

## Coût et pièges
Droits administrateur nécessaires, et `ppp` installé. Il faut un compte sur la passerelle visée.
Autoriser `sudo` à des utilisateurs non fiables est risqué à cause de `--pppd-plugin`.

## Ce que ce n'est pas
Pas un serveur VPN.
Certaines pages SSO en JavaScript demandent un navigateur externe pour obtenir le cookie.

## Alternatives
openfortivpn-webview complète l'outil pour l'authentification web, il ne le remplace pas.

## Pour toi
Utile si ton entreprise impose un VPN Fortinet pour atteindre des serveurs de calcul depuis Linux.

