---
schema: 1
depot: TencentCloud/tencentcloud-sdk-go
source_readme_sha: 5c156df5739333a4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer, clé d'API, service tiers]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# TencentCloud/tencentcloud-sdk-go

> **SDK Go officiel** pour appeler les API de Tencent Cloud, produit par produit.

## Le problème
Appeler une API cloud à la main oblige à signer les requêtes, gérer identifiants, erreurs et limites de débit.

## Ce que ça fait vraiment
Code généré : un sous-dossier par produit avec requêtes et réponses, adossé à `common` pour identifiants (six méthodes), signature TC3, réessais, proxy, bascule de région et client générique. Installation produit par produit.

## Comment c'est branché
```mermaid
flowchart TD
  EX["examples"] --> PROD["tencentcloud/vm et autres produits"]
  PROD --> COM["tencentcloud/common"]
  EXC["examples/common"] --> COM
  TST["testing/integration"] --> COM
  DOC["products.md"] --> PROD
```

## Essayer
```bash
go get -v -u github.com/tencentcloud/tencentcloud-sdk-go/tencentcloud/common
go get -v -u github.com/tencentcloud/tencentcloud-sdk-go/tencentcloud/cvm
```

## Coût et pièges
SDK sous Apache-2.0, services facturés. Il faut SecretID et SecretKey, et activer certains produits. Les réessais sont désactivés par défaut ; des erreurs EOF sont possibles avec le keep-alive.

## Ce que ce n'est pas
Ce n'est pas un client multi-cloud. Les messages reviennent en chinois par défaut, et l'anglais n'est pas pris en charge partout.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si votre employeur héberge sur Tencent Cloud : sans ce fournisseur, le SDK n'a aucun usage.

