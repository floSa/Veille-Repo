---
schema: 1
depot: byJoey/cfnew
source_readme_sha: acfe8ff820785825
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# byJoey/cfnew

> **Relais proxy** sur Cloudflare Workers, piloté par un panneau externe, pour usage personnel.

## Le problème
Héberger soi-même un proxy demande un serveur et la génération d'abonnements clients à la main.

## Ce que ça fait vraiment
Un seul `_worker.js` accepte VLESS WebSocket, Trojan WebSocket et VLESS XHTTP.
Il sort en direct ou via ProxyIP, SOCKS5 ou HTTP(S).
La console, les abonnements et le choix d'adresses sont déplacés dans un panneau séparé.
La configuration est persistée en KV si l'on en lie un.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> WK["_worker.js"]
  VR["docs/variables.md"] --> WK
  RL["docs/releases/2026.10.17.2.md"] --> PK["scripts/package-release.py"]
  PK --> WK
  PK --> ZP["Pages.zip et SHA256SUMS"]
```

## Essayer
```bash
python3 scripts/package-release.py --output dist --tag v2026.10.17.2
```
Cette commande emballe une version ; le déploiement se fait en envoyant `Pages.zip` dans la console Cloudflare.

## Coût et pièges
Compte Cloudflare requis. La protection de CPU gratuit coupe les connexions au-delà de 384 Kio ou 96 blocs.
L'UUID vaut mot de passe. La légalité et les conditions de la plateforme sont à vérifier.

## Ce que ce n'est pas
Pas un VPN complet : ni UDP général ni QUIC.
Le panneau et ses règles vivent dans un autre dépôt, avec leur propre licence.

## Alternatives
- cfnew-panel : le panneau compagnon, à héberger soi-même plutôt que d'utiliser l'instance publique.

## Pour toi
Ignorer : sans licence déclarée et sans usage data ou IA, le risque d'usage dépasse l'intérêt.

