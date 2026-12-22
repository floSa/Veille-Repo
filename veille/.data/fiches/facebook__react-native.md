---
schema: 1
depot: facebook/react-native
source_readme_sha: cd1286873f407918
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# facebook/react-native

> **Ancienne adresse** du framework React Native, même README que react/react-native.

## Le problème
Développer deux applications natives distinctes pour iOS et Android double le travail.

## Ce que ça fait vraiment
Le contenu est celui de React Native : composants React rendus en vues natives, modules natifs et Fast Refresh.
Son dernier push (2026-10-26) est plus ancien que celui de react/react-native (2026-11-23).

## Comment c'est branché
```mermaid
flowchart TD
  components["React Components"] --> bridge["Native Module Bridge"]
  bridge --> registry["Native Module Registry"]
  bridge --> hermes["Hermes JS Engine"]
  ui["UIManager.h"] --> renderer["Renderer"]
  bridge --> ui
  metro["Metro Bundler"] --> components
```

## Essayer
```bash
npx create-expo-app@latest
```

## Coût et pièges
Gratuit sous MIT. Le schéma fourni décrit un « bridge » issu d'une analyse générique, à prendre avec prudence.

## Ce que ce n'est pas
Ce n'est pas un second projet distinct. Pour suivre les évolutions, viser le dépôt react/react-native.

## Alternatives
- react/react-native : même projet, activité plus récente.

## Pour toi
Doublon d'une autre entrée de la veille : suis uniquement react/react-native pour éviter de lire deux fois la même chose.

