---
schema: 1
depot: fluttercandies/extended_text_field
source_readme_sha: f9e50832f84f441e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# fluttercandies/extended_text_field

> **Champ de texte** Flutter enrichi avec images en ligne, mentions et barre de sélection personnalisée.

## Le problème
Le `TextField` officiel gère mal le texte mêlé d'images et ne construit pas de mentions.

## Ce que ça fait vraiment
Transforme des motifs comme `@nom` en segments spéciaux, avec images et widgets insérés.
Copie la valeur réelle du texte.
Permet de bloquer le clavier système pour brancher un clavier personnalisé.

## Comment c'est branché
```mermaid
flowchart TD
  E["extended_text_field.dart"] --> TF["text_field.dart"]
  TF --> ET["editable_text.dart"]
  ET --> R["rendering/editable.dart"]
  TF --> S["text_selection.dart"]
  B["keyboard/binding.dart"] --> F["focus_node.dart"]
```

## Essayer
```yaml
dependencies:
  extended_text_field: 11.0.1-ohos
```
Variante HarmonyOS indiquée par le README.

## Coût et pièges
Besoin réel : Flutter. Le code dérive d'une copie des sources officielles, à resynchroniser à chaque version de Flutter.

## Ce que ce n'est pas
Pas un éditeur de texte riche complet. Les textes spéciaux ne sont pas traités en écriture de droite à gauche ni en mode masqué.

## Alternatives
Aucune nommée dans le README, hors le `TextField` officiel.

## Pour toi
Ignorer : composant d'interface mobile, sans rapport avec la data.

