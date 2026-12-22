---
schema: 1
depot: fish2018/pansou
source_readme_sha: 6ddc561a5425c8b2
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# fish2018/pansou

> **API de recherche** de liens de disques cloud via des canaux Telegram et des plugins.

## Le problème
Les liens de partage sont éparpillés entre canaux Telegram et sites, souvent expirés.
Les chercher un par un est lent.

## Ce que ça fait vraiment
Une API Go lance en parallèle la recherche sur des canaux Telegram et des plugins activés, puis classe et trie les liens par type de disque (Baidu, Quark, magnet, etc.).
Un cache à deux niveaux (mémoire et disque) accélère les requêtes répétées.
Une route séparée vérifie si un lien de partage est encore valide. L'authentification JWT est optionnelle.

## Comment c'est branché
```mermaid
flowchart TD
  R["router.go"] --> H["handler.go"]
  R --> C["check_handler.go"]
  H --> S["search_service.go"]
  S --> P["plugin.go"]
  S --> T{{"canaux Telegram"}}
  S --> K[("cache à deux niveaux")]
  C --> CS["check_service.go"]
```

## Essayer
```bash
docker run -d --name pansou -p 8888:8888 ghcr.io/fish2018/pansou:latest
curl "http://localhost:8888/api/search?kw=速度与激情&res=merge&src=tg"
```

## Coût et pièges
Gratuit. Plugins à activer explicitement ; proxy SOCKS5 éventuel pour joindre Telegram. Compilation depuis les sources : Go 1.18+. Changer les identifiants d'exemple avant toute exposition.

## Ce que ce n'est pas
Ce n'est pas un hébergeur de fichiers : il agrège des liens publiés par des tiers, dont la légalité n'est pas vérifiée.
La documentation est en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : agrégateur de liens sans rapport avec la data ou le MLOps, avec un risque juridique sur les contenus.

