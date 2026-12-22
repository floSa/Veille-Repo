---
schema: 1
depot: travisvn/stop-tahoe-update
source_readme_sha: 585389809c7e8c88
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# travisvn/stop-tahoe-update

> Profil et scripts qui reportent la mise à niveau majeure de macOS, pour utilisateurs prudents.

## Le problème
macOS propose sans cesse la version majeure suivante. Une mise à niveau involontaire peut casser un environnement de travail.

## Ce que ça fait vraiment
Installe un profil de configuration utilisant les clés officielles d'Apple pour différer les mises à niveau majeures de 90 jours.
Fournit des scripts d'installation, de vérification et de retrait.
Un guide retire la pastille rouge des Réglages Système.

## Comment c'est branché
```mermaid
flowchart TD
  MC["profiles/deferral-90days.mobileconfig"] --> IN["scripts/install-profile.sh"]
  IN --> MAC["Profil installé"]
  MAC --> ST["scripts/status.sh"]
  UN["scripts/uninstall-profile.sh"] --> MAC
  RM["README.md"] --> IN
```

## Essayer
```bash
git clone https://github.com/travisvn/stop-tahoe-update.git
cd stop-tahoe-update
chmod +x ./scripts/*.sh
./scripts/install-profile.sh profiles/deferral-90days.mobileconfig
./scripts/status.sh
```

## Coût et pièges
Sur les macOS récents, il faut valider le profil à la main dans les Réglages Système. La durée réelle au-delà de 90 jours n'est pas garantie.

## Ce que ce n'est pas
Ce n'est pas un blocage définitif : Apple documente 90 jours au plus. Le comportement peut changer d'une version à l'autre.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si ton poste de développement est un Mac : un report réversible protège ton environnement, mais ne remplace pas une politique de parc.

