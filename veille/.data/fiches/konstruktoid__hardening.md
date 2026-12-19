---
schema: 1
depot: konstruktoid/hardening
source_readme_sha: 36e55f9137640ec3
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# konstruktoid/hardening

> Script shell de durcissement d'un serveur Ubuntu, pour administrateurs système.

## Le problème
Un serveur Ubuntu fraîchement installé a des réglages permissifs que l'on corrige à la main, sans trace ni cohérence.

## Ce que ça fait vraiment
`ubuntu.sh` lit `ubuntu.cfg` puis exécute une série de fonctions : SSH, pare-feu UFW, auditd, sysctl, modules noyau désactivés, PAM, mots de passe, AIDE, rkhunter, USBGuard, AppArmor. Environ 760 tests Bats vérifient les réglages, avec scripts Vagrant, Lynis et OpenSCAP.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["ubuntu.cfg"] --> MAIN["ubuntu.sh"]
  MAIN --> SSH["scripts/sshdconfig"]
  MAIN --> AUD["scripts/auditd"]
  MAIN --> UFW["scripts/ufw"]
  MAIN --> SYS["scripts/sysctl"]
  AUD --> RULES["misc/audit-base.rules"]
  TEST["runTests.sh"] --> BATS["tests/sshd.bats"]
```

## Essayer
```bash
sudo apt-get -y install git net-tools procps --no-install-recommends
git clone https://github.com/konstruktoid/hardening.git
sudo bash ubuntu.sh
```

## Coût et pièges
Gratuit. Variable `CHANGEME` à renseigner dans `ubuntu.cfg`, sinon le script échoue. Teste-le d'abord hors production : il désactive USB-storage, supprime des paquets (dont git) et coupe l'authentification SSH par mot de passe.

## Ce que ce n'est pas
Pas idempotent et plus activement maintenu, selon le README. Pour un résultat reproductible, l'auteur recommande la collection Ansible.

## Alternatives
konstruktoid/ansible-collection-hardening : version idempotente et maintenue.

## Pour toi
À surveiller : bonne checklist de durcissement pour tes serveurs, mais préfère la collection Ansible plutôt que ce script.

