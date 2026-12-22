---
schema: 1
depot: httpswift/swifter
source_readme_sha: 8c473d2fa0ff56ea
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [dernier commit ancien]
verdict: ignorer
---

# httpswift/swifter

> Petit moteur de serveur HTTP écrit en Swift, avec WebSockets.

## Le problème
Embarquer un serveur HTTP dans une application Swift sans framework lourd.

## Ce que ça fait vraiment
Routes déclarées en quelques lignes, partage de fichiers, redirections, HTML et WebSockets.
Parser et routeur maison sur sockets.

## Comment c'est branché
```mermaid
flowchart TD
  H1["HttpServer.swift"] --> H2["HttpServerIO.swift"]
  H2 --> H3["HttpParser.swift"]
  H3 --> H4["HttpRouter.swift"]
  H4 --> R2["HttpResponse.swift"]
  H4 --> R3["Files.swift"]
  H4 --> R4["WebSockets.swift"]
```

## Essayer
```bash
docker run -d -p 9080:9080 -v `pwd`:/Swifter -w /Swifter --name Swifter swift bash -c "swift run"
```

## Coût et pièges
Gratuit, BSD-3-Clause. La branche 2.0 est expérimentale ; dernier push en 2024.

## Ce que ce n'est pas
Pas un framework web complet.
La sécurité pour une exposition publique n'est pas documentée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : écosystème Swift, inutile dans une pile Python.

