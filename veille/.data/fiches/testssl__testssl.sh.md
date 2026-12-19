---
schema: 1
depot: testssl/testssl.sh
source_readme_sha: dcc41d56a64288c4
ecrite_le: 2026-12-19
nature: outil
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: adopter
---

# testssl/testssl.sh

> Script shell qui vérifie les protocoles, chiffrements et failles TLS d'un serveur, pour admins et DevOps.

## Le problème
Savoir si un serveur accepte encore de vieux protocoles ou des chiffrements faibles demande de multiples commandes openssl.

## Ce que ça fait vraiment
Un seul script bash teste n'importe quel service TLS ou STARTTLS sur n'importe quel port : protocoles, chiffrements, échange de clés, certificats, failles connues. La sortie est lisible, avec export CSV, JSON ou HTML. Un binaire openssl est fourni dans bin.

## Comment c'est branché
```mermaid
flowchart TD
  A["testssl.sh"] --> B["bin/openssl.Linux.x86_64"]
  A --> C["etc/Mozilla.pem"]
  A --> D["etc/client-simulation.txt"]
  A --> E["etc/cipher-mapping.txt"]
  A --> F["etc/tls_data.txt"]
```

## Essayer
```bash
git clone --depth 1 https://github.com/testssl/testssl.sh.git --branch 3.3dev
docker run --rm -it ghcr.io/testssl/testssl.sh <your_cmd_line>
```

## Coût et pièges
Gratuit. Il faut bash 3.2 ou plus. L'image Dockerhub cesse de fonctionner le 31 décembre 2026 : utiliser GHCR. Licence GPL-2.0. La branche 3.3dev change encore.

## Ce que ce n'est pas
Pas un service web : l'auteur déconseille de l'exposer ainsi. Il audite une configuration TLS, il ne corrige rien. À lancer sur tes propres serveurs.

## Alternatives
Aucune alternative nommée dans le README (des front-ends et plugins tiers sont listés).

## Pour toi
Adopter : un contrôle TLS d'une ligne, sans installation, utile pour vérifier l'endpoint de ton API de modèle avant mise en production.

