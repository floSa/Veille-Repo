---
schema: 1
depot: T-Auto/dsh-ops
source_readme_sha: 0401e16aba3d1839
ecrite_le: 2026-12-19
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# T-Auto/dsh-ops

> Plugin pour l'application DSH (DeepSeek Harness) qui ajoute des outils plus économes en tokens.

## Le problème
Les outils par défaut d'un agent de code consomment beaucoup de tokens, avec des tours d'appels répétitifs.

## Ce que ça fait vraiment
Le README est en chinois. Il annonce des outils « ops » supplémentaires qui masquent certains outils officiels, un chargement dynamique d'outils spécialisés, un bash fourni pour Windows (environ 100 Mo) et un préréglage de trajectoires pour appeler plusieurs outils en une fois. Il ajoute environ 1 000 tokens au prompt système, désactivable.

## Comment c'est branché
```mermaid
flowchart TD
  A["Application DSH"] --> B["Plugin dsh-ops"]
  B --> C["Outils ops (toujours chargés)"]
  B --> D["Chargement dynamique"]
  B --> E["Bash niubash (Windows)"]
  B --> F["PTC SDK (18 API)"]
```

## Essayer
```bash
npx --yes dsh-ops@latest install --profile desktop
npx --yes dsh-ops@latest status --profile desktop
npx --yes dsh-ops@latest uninstall --profile desktop
```

## Coût et pièges
Gratuit, mais il suppose l'application DSH et son CLI déjà installés. Le plugin est tributaire d'une plage de versions de DSH. Les gains de tokens annoncés ne sont pas mesurés dans le README. Le chargement du bash Windows ajoute une charge tierce.

## Ce que ce n'est pas
Pas un agent ni un framework : un plugin pour un seul hôte. Il n'est pas compatible avec d'autres assistants de code.

## Alternatives
Aucune alternative nommée dans le README (dsh-live-compact est un plugin complémentaire).

## Pour toi
Ignorer : il ne sert que si tu utilises DSH ; sinon aucun lien avec ton travail data ou MLOps.

