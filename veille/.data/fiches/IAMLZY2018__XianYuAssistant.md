---
schema: 1
depot: IAMLZY2018/XianYuAssistant
source_readme_sha: 58745954005a86e1
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, compte à créer, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# IAMLZY2018/XianYuAssistant

> **Automatise la gestion de boutiques Xianyu : livraison, réponses et messages.**

## Le problème
Un vendeur de biens virtuels doit répondre et livrer à la main, à toute heure.

## Ce que ça fait vraiment
Connecte des comptes Xianyu par QR code et WebSocket, envoie automatiquement les codes après paiement et répond par mots-clés. Une réponse IA avec le modèle Qwen et une base vectorielle par produit est proposée. Des délais aléatoires évitent d'être détecté comme robot.

## Comment c'est branché
```mermaid
flowchart TD
  VUE["vue-code/src"] --> JV["src/main (Spring Boot)"]
  SOL["scripts/patchright_solver.py"] --> JV
  POM["pom.xml"] --> JV
  DK["Dockerfile"] --> POM
  INS["install.sh"] --> DK
```

## Essayer
```bash
docker run -d \
  --name xianyu-assistant \
  -p 12400:12400 \
  -v $(pwd)/data/dbdata:/app/dbdata \
  -v $(pwd)/data/logs:/app/logs \
  --restart unless-stopped \
  iamlzy/xianyuassistant:latest
```

## Coût et pièges
Clé Alibaba Cloud pour l'IA. Cookies et jetons de compte sont stockés en base locale. La vérification par glissière et les protections anti-robot peuvent bloquer le compte. Java 21 sans Docker.

## Ce que ce n'est pas
Pas un outil officiel de Xianyu. L'auteur le réserve à l'apprentissage et déconseille l'usage commercial. Le risque de sanction du compte reste à ta charge.

## Alternatives
- zhinianboke/xianyu-auto-reply : version Python qui a servi de référence.

## Pour toi
À ignorer : lié à une plateforme chinoise et à un contournement de détection ; seule l'intégration RAG par produit mériterait un coup d'œil.

