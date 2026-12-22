---
schema: 1
depot: Astromations/Hazy
source_readme_sha: 23da29ccaa942390
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# Astromations/Hazy

> **Thème translucide** pour le client Spotify, appliqué avec Spicetify.

## Le problème
L'apparence de Spotify n'est pas personnalisable nativement.

## Ce que ça fait vraiment
Injecte un style translucide avec fonds personnalisés ou pochette d'album.
Une variante module existe pour Spicetify v3 en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  IS["install.sh"] --> UC["user.css"]
  IP["install.ps1"] --> UC
  UC --> CI["color.ini"]
  UC --> TJ["theme.js"]
  I3["install-v3.sh"] --> MF["manifest.json"]
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/Astromations/Hazy/main/install.sh | sh
spicetify config current_theme Hazy
spicetify apply
```

## Coût et pièges
Gratuit ; Spotify et Spicetify requis. Une mise à jour de Spotify peut casser le thème, et le script `curl | sh` se relit avant.

## Ce que ce n'est pas
Pas une fonctionnalité officielle de Spotify.

## Alternatives
- Aucune proposée ; le thème se base sur DynamicDefault et Bloom.

## Pour toi
Ignorer : pure décoration.

