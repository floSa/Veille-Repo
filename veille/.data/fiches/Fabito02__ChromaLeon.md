---
schema: 1
depot: Fabito02/ChromaLeon
source_readme_sha: cf792d7d5c810db8
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Fabito02/ChromaLeon

> **Extension GNOME Shell** qui adapte les couleurs du bureau au fond d'écran.

## Le problème
Les couleurs d'accent de GNOME ne suivent pas le fond d'écran, ni partout de façon cohérente.

## Ce que ça fait vraiment
Extrait la couleur du fond d'écran et l'applique au Shell, aux applications GTK 3 et 4 et aux Flatpak.
Recolore aussi des dossiers et certaines icônes, avec CSS personnalisé et sélecteur de fonds.
`themeUtils.js` injecte les couleurs dans les gabarits de `templates/`.

## Comment c'est branché
```mermaid
flowchart TD
  A["extension.js"] --> B["chromaleon.js"]
  B --> C["utils/colorUtils.js"]
  C --> D["utils/themeUtils.js"]
  D --> E["templates/gtk et shell"]
  B --> F["utils/recolorUtils.js"]
  G["prefs.js"] --> H["schemas gschema.xml"]
  H --> A
```

## Essayer
```bash
git clone https://github.com/Fabito02/ChromaLeon
mv ChromaLeon ~/.local/share/gnome-shell/extensions/user-accent-colors@fabito02
glib-compile-schemas ~/.local/share/gnome-shell/extensions/user-accent-colors@fabito02/schemas/
gnome-extensions enable user-accent-colors@fabito02
```

## Coût et pièges
Gratuit. Conflit direct avec l'extension User Theme, à désactiver.
Redémarrage du Shell ou reconnexion sous Wayland nécessaire.

## Ce que ce n'est pas
Ce n'est pas un thème complet ni compatible avec tout thème : il est conçu pour Adwaita.
La compatibilité étendue demande le dépôt ChromaLeon Preload.

## Alternatives
Aucune alternative proposée dans le README.

## Pour toi
À ignorer côté métier, car c'est du confort de bureau Linux, sans apport data ou IA.

