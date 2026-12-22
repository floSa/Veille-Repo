---
schema: 1
depot: khaosdoctor/dontquotetheai
source_readme_sha: 1187d081065761e3
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# khaosdoctor/dontquotetheai

> **Page satirique à envoyer à qui colle des réponses d'IA sans les lire.**

## Le problème
Recevoir des pavés générés que l'expéditeur n'a manifestement pas lus.

## Ce que ça fait vraiment
HTML statique en une version douce, une version énervée et une page étudiants, traduites.
Des scripts CI vérifient les traductions et régénèrent balises SEO et images.
Publié par Cloudflare.

## Comment c'est branché
```mermaid
flowchart TD
  A["index.html"] --> S["styles.css"]
  B["angry/index.html"] --> S
  H["check-translations.mjs"] --> F["fr.html"]
  E["sync-hreflang.mjs"] --> A
  G["build-og-images.mjs"] --> A
  A --> W["wrangler.jsonc"]
```

## Essayer
```bash
python3 -m http.server
```

## Coût et pièges
Gratuit (MIT). La version énervée n'est pas à envoyer à un responsable.
Beaucoup de pages étudiants sont traduites par machine.

## Ce que ce n'est pas
Pas une critique de l'usage de l'IA : le message est de relire avant de coller.
Ce n'est pas un outil de détection.

## Alternatives
Aucune nommée comme dépôt dans le README.

## Pour toi
Ignorer comme dépôt : le lien peut servir en équipe, mais il n'y a rien à intégrer.

