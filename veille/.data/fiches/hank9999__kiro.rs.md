---
schema: 1
depot: hank9999/kiro.rs
source_readme_sha: 0b6c8fdc910cd0ff
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# hank9999/kiro.rs

> **Proxy Rust** qui expose une API Anthropic au-dessus d'un compte Kiro, pour développeurs.

## Le problème
Les identifiants Kiro ne s'utilisent pas directement avec les clients qui parlent l'API Anthropic, comme Claude Code.

## Ce que ça fait vraiment
Convertit les requêtes Anthropic en requêtes Kiro, décode le flux binaire et le renvoie en SSE. Rafraîchit les jetons OAuth, gère plusieurs comptes avec bascule ou répartition, des proxys par compte et une interface d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  A["router.rs"] --> B["handlers.rs"]
  B --> C["converter.rs"]
  C --> D["provider.rs"]
  D --> E["token_manager.rs"]
  D --> F["parser/decoder.rs"]
  F --> G["stream.rs"]
  H["admin-ui"] --> I["admin/router.rs"]
```

## Essayer
Après avoir créé `config.json` et `credentials.json` :
```bash
cd admin-ui && pnpm install && pnpm build
cargo build --release
./target/release/kiro-rs
docker-compose up
```

## Coût et pièges
Il faut des jetons Kiro extraits de l'IDE, à protéger. La rotation de comptes et le masquage d'empreinte peuvent enfreindre les conditions du fournisseur et mener à une suspension. Des sessions bloquées en écriture de fichier sont signalées.

## Ce que ce n'est pas
Pas un accès officiel : le projet se dit sans lien avec AWS, Kiro ou Anthropic, réservé à la recherche et à tes risques. Le nombre de jetons en entrée n'est qu'estimé sur `/v1`.

## Alternatives
- kiro2api : projet dont une partie de la logique s'inspire.
- proxycast : autre référence citée par l'auteur.

## Pour toi
À ignorer : détourner un abonnement par un proxy non officiel est fragile et risqué, préfère l'API officielle.

