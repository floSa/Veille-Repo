---
schema: 1
depot: KhanhNguyen9872/Ninja_Server_Termux
source_readme_sha: 6f727305e9f113ab
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# KhanhNguyen9872/Ninja_Server_Termux

> **Scripts qui installent** un serveur privé du jeu mobile Ninja School sous Termux Android.

## Le problème
Héberger un serveur de ce jeu sur un téléphone demande une installation manuelle selon l'architecture.
Le dépôt l'enchaîne par un script.

## Ce que ça fait vraiment
Le script d'installation choisit la variante 32 ou 64 bits et extrait les fichiers.
Un menu lance ensuite le serveur et sa base via des bibliothèques natives et un script `tamp`.
Une clé à demander à l'auteur (Zalo ou Facebook) est mentionnée.

## Comment c'est branché
```mermaid
flowchart TD
  SI["script_install.sh"] --> IN["install.sh"]
  IN --> B32["bin32/install.sh"]
  IN --> B64["binx64/install.sh"]
  IN --> MN["menu.sh"]
  MN --> NJ["CONF_FILE/ninja.sh"]
  NJ --> LN["lib/libninja.so"]
```

## Essayer
```bash
function install () {
  clear; curl -L --max-redirs 15 --progress-bar "https://khanhnguyen9872.github.io/Ninja_Server_Termux/script_install.sh" --output script_install.sh && bash script_install.sh || echo "Internet ERROR"; unset install
}
install
```

## Coût et pièges
Termux sur Android 7 à 12 (12 peut planter). La commande exécute un script distant sans vérification.
Binaires natifs non auditables d'après la fiche ; clé à obtenir auprès de l'auteur.

## Ce que ce n'est pas
Pas un serveur officiel du jeu ; les droits sur les sources distribuées ne sont pas documentés.
Pas maintenu comme un produit : l'auteur dit avoir renoncé à refactorer son code.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : loisir sans rapport avec la data, avec un script distant exécuté à l'aveugle et des droits incertains.

