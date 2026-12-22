---
schema: 1
depot: malcommac/SwiftRichString
source_readme_sha: 74a6e8e322710a07
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# malcommac/SwiftRichString

> Bibliothèque Swift de textes mis en forme, pour développeurs d'applications Apple.

## Le problème
Construire des chaînes attribuées à la main est verbeux et répétitif.

## Ce que ça fait vraiment
Des objets `Style` regroupent les attributs réutilisables.
Elle rend des chaînes balisées en XML et applique des styles par expression régulière.
Elle insère des images locales ou distantes et s'intègre à Interface Builder.

## Comment c'est branché
```mermaid
flowchart TD
  proto["StyleProtocol.swift"] --> st["Style.swift"]
  proto --> grp["StyleGroup.swift"]
  grp --> xml["XMLStringBuilder.swift"]
  mgr["StylesManager.swift"] --> st
  ext["AttributedString+Extension.swift"] --> st
```

## Essayer
Aucune commande documentée dans la partie lue du README, qui présente des exemples Swift.

## Coût et pièges
Gratuit, sans dépendance externe ; aucun push depuis juillet 2023.

## Ce que ce n'est pas
Pas un moteur HTML : seules des balises simples sont interprétées.
Pas un moteur de rendu Markdown.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utilitaire d'interface Swift peu actif, sans lien avec la data ou l'IA.

