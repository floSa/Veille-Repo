---
schema: 1
depot: nginx/nginx-tests
source_readme_sha: 927457bc9e443b58
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# nginx/nginx-tests

> **Suite de tests** Perl de nginx, pour développeurs du serveur ou de ses modules.

## Le problème
Vérifier qu'un nginx modifié ou un module ne casse rien demande des scénarios reproductibles.

## Ce que ça fait vraiment
Lance un binaire nginx réel et exécute des fichiers `.t` avec `prove`.
Génère configurations et requêtes pour HTTP, HTTP/2, HTTP/3, stream et mail.
Se règle par variables d'environnement, avec conservation des journaux pour déboguer.

## Comment c'est branché
```mermaid
flowchart TD
  TN["lib/Test/Nginx.pm"] --> PR["proxy.t"]
  TN --> H2["Nginx/HTTP2.pm"]
  H2 --> HH["h2.t"]
  TN --> H3["Nginx/HTTP3.pm"]
  H3 --> H3T["h3_proxy.t"]
  TN --> SP["stream_proxy.t"]
```

## Essayer
```bash
TEST_NGINX_BINARY=/path/to/nginx prove .
```

## Coût et pièges
Perl et un binaire nginx requis. Les tests occupent des ports locaux entre 8000 et 8999.
Les tests dits non sûrs sont désactivés par défaut.

## Ce que ce n'est pas
Pas un outil de test de charge.
Pas un validateur de ta configuration de production.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : utile uniquement si tu développes un module nginx.

