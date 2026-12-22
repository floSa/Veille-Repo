---
schema: 1
depot: Yubico/yubioath-flutter
source_readme_sha: a0fbcda82d513fbe
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Yubico/yubioath-flutter

> **Application officielle** de gestion des YubiKey et de leurs codes à usage unique.

## Le problème
Stocker les secrets 2FA sur le téléphone expose les comptes ; la clé matérielle a besoin d'une interface.

## Ce que ça fait vraiment
Elle affiche les informations de la clé et gère les codes OATH gardés sur celle-ci.
Elle configure PIN, empreintes, passkeys FIDO, certificats PIV et emplacements OTP, et permet la réinitialisation.
Sur ordinateur elle passe par un helper Rust, sur Android par du code natif.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> app["lib/app/"]
  app --> fido["lib/fido/"]
  app --> wid["lib/widgets/"]
  app --> andr["lib/android/"]
  app --> help["helper/src Rust"]
  help --> desk["windows/ linux/ macos/"]
```

## Essayer
Aucune commande documentée : télécharger depuis le site de Yubico.

## Coût et pièges
Application gratuite mais YubiKey à acheter. Linux demande `pcscd` et des permissions HID.
La variable `_YA_TRAY_CLIPBOARD` reçoit les codes : n'y mettre qu'un binaire de confiance.

## Ce que ce n'est pas
Ce n'est pas une application 2FA autonome : sans clé, elle ne sert à rien.
La version iOS est un dépôt distinct.

## Alternatives
- Yubico/yubikey-manager : pour la ligne de commande.

## Pour toi
Sans lien avec la data ; à installer seulement si tu possèdes une YubiKey pour protéger tes accès.

