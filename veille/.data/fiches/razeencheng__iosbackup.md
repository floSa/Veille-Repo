---
schema: 1
depot: razeencheng/iosbackup
source_readme_sha: c924fb3a316b59db
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# razeencheng/iosbackup

> Sauvegarde d'iPhone et d'iPad sur ton NAS Linux, pilotée depuis un navigateur.

## Le problème
Sauvegarder un iPhone sans iCloud ni ordinateur allumé impose de brancher le câble à chaque fois.

## Ce que ça fait vraiment
Un serveur Go mono-administrateur lance des sauvegardes via libimobiledevice, usbmuxd et netmuxd dans un conteneur privilégié. Détection USB, sauvegardes planifiées et en Wi-Fi, inspection en lecture seule, notifications optionnelles (Telegram, SMTP, webhook...). Un connecteur permet de brancher l'appareil sur une autre machine.

## Comment c'est branché
```mermaid
flowchart TD
  A["cmd/iosbackup/main.go"] --> B["internal/app/http_server.go"]
  B --> C["internal/app/backup.go et scheduler.go"]
  C --> D["internal/app/muxd.go"]
  C --> E["internal/backupstore/"]
  C --> F["internal/app/notification.go"]
  G["cmd/iosbk-connector/main.go"] --> H["internal/connector/"]
```

## Essayer
```bash
mkdir -p "$HOME/iosbackup-deploy" && cd "$HOME/iosbackup-deploy"
curl -fL https://raw.githubusercontent.com/razeencheng/iosbackup/main/compose.yaml -o compose.yaml
docker compose up -d
docker compose logs iosbackup
```

## Coût et pièges
Gratuit. Le conteneur exige `--privileged`, `--network host` et l'accès USB : accès équivalent à l'hôte, à ne jamais exposer sur Internet. Il faut assez de disque pour une sauvegarde complète et conserver `data/configs` (clé maître).

## Ce que ce n'est pas
Pas un service multi-utilisateur. Restauration complète, désempaquetage et suppression locale sont expérimentaux et désactivés par défaut. Windows et macOS ne sont pas supportés nativement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : sauvegarde personnelle de téléphone sans rapport avec la data ou le MLOps, et exécutée en conteneur privilégié.

