---
schema: 1
depot: hakwerk/labca
source_readme_sha: f196a8f0e1eec3ee
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# hakwerk/labca

> **Autorité de certification interne avec ACME et interface web, pour réseaux privés.**

## Le problème
Les applications internes finissent avec des certificats auto-signés, et les utilisateurs apprennent à ignorer les alertes du navigateur.

## Ce que ça fait vraiment
Installe Boulder, le serveur ACME de Let's Encrypt, avec une interface web de gestion.
Les clients comme certbot ou dehydrated obtiennent et renouvellent leurs certificats automatiquement.
L'interface gère certificats, journaux, sauvegardes et pages publiques de téléchargement de la racine.

## Comment c'est branché
```mermaid
flowchart TD
  NG["nginx.conf"] --> MAIN["gui/main.go"]
  MAIN --> ACME["gui/acme.go"]
  MAIN --> CERT["gui/certificate.go"]
  PS["patch.sh"] --> PATCH["patches/ca_ca.patch"]
  RNW["renew"] --> CERT
  CTRL["control.sh"] --> MAIN
```

## Essayer
```bash
git clone https://github.com/hakwerk/labca.git
cd labca/build
export LABCA_FQDN=labca.example.com
docker compose up -d
```

## Coût et pièges
Gratuit. Il faut un nom DNS local, pas une simple IP, et la racine doit être installée sur chaque poste. La clé racine doit rester sur le système depuis la v25.02.

## Ce que ce n'est pas
Ce n'est pas une autorité publique et cela ne tourne pas sur Raspberry Pi. L'auteur précise un usage à tes risques.

## Alternatives
- step-ca : prévu en version autonome décrite dans un README séparé du projet.

## Pour toi
À surveiller si tu héberges des services ML internes en HTTPS, sinon inutile.

