---
schema: 1
depot: shiaho777/web-to-app
source_readme_sha: 66850bcf801b9d16
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# shiaho777/web-to-app

> **Une application Android qui fabrique des APK** depuis un site ou un projet web, sur le téléphone.

## Le problème
Transformer un site en application demande habituellement un PC et les outils Android.

## Ce que ça fait vraiment
Modifie un gabarit d'APK, injecte configuration et ressources, puis signe (et exporte en AAB pour Google Play).
Exécute des serveurs Node.js, PHP, Python, Go ou WordPress dans l'application.
Embarque un agent à outils relié à un modèle de ton choix, et des extensions navigateur.

## Comment c'est branché
```mermaid
flowchart TD
  user["Utilisateur"] --> agent["AgentEngine.kt"]
  agent --> build["ApkBuilder.kt"]
  build --> export["AppExporter.kt"]
  export --> aab["AabExportCoordinator.kt"]
  shell["ShellModeManager.kt"] --> eng["BrowserEngine.kt"]
  shell --> node["NodeService.kt"]
```

## Essayer
Aucune commande : installer l'APK depuis GitHub Releases (Android 7.0 ou plus), puis « Create » et « Build APK ».

## Coût et pièges
Gratuit ; l'agent consomme une clé de modèle à ta charge. Des binaires sont téléchargés à la demande.
Déguisement d'empreinte, usurpation TLS, clonage d'applications et pont MITM : risques d'abus et de rejet par les antivirus ou Google Play.

## Ce que ce n'est pas
Ce n'est pas un simple emballage d'URL, ni un outil de développement Android classique.
Les types à serveur embarqué ne sont pas publiables sur Google Play.

## Alternatives
Aucune alternative nommée ; le README se compare à Termux.

## Pour toi
À ignorer : surface fonctionnelle énorme, un seul auteur, fonctions sensibles, et aucun apport data ou MLOps.

