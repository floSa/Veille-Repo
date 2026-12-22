---
schema: 1
depot: akitaonrails/distrobox-gaming
source_readme_sha: 681bb6a2d946cf90
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [GPU, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# akitaonrails/distrobox-gaming

> **Playbooks Ansible** qui montent une distrobox Arch de jeu rétro avec émulateurs configurés.

## Le problème
Réinstaller et régler une douzaine d'émulateurs à la main est long et non reproductible.

## Ce que ça fait vraiment
Crée le conteneur, installe les paquets, sème les configurations, lie BIOS et ROMs, génère les lanceurs, sauvegarde et restaure.
De nombreux rôles optionnels couvrent mods, textures et jeux sous Wine.

## Comment c'est branché
```mermaid
flowchart TD
  vars["group_vars et host_vars"] --> roles["roles"]
  pb["playbooks"] --> roles
  coll["collections/requirements.yml"] --> pb
  roles --> cfgd["config/docker"]
  scr["scripts"] --> data["steam-proton-compat.json"]
```

## Essayer
```bash
cd ansible
ansible-galaxy collection install -r collections/requirements.yml
cp host_vars/localhost.yml.example host_vars/localhost.yml
ansible-playbook site.yml
```

## Coût et pièges
Gratuit ; chemins et UID 1026 calés sur le NAS de l'auteur, à surcharger. ROMs, BIOS et jeux à fournir soi-même.

## Ce que ce n'est pas
Pas une distribution clé en main ni une source de jeux.
Sans licence déclarée.

## Alternatives
- Aucune citée comme remplaçante dans le README.

## Pour toi
À surveiller : non pour le jeu, mais comme exemple concret d'environnement reproductible par Ansible et conteneur avec GPU NVIDIA.

