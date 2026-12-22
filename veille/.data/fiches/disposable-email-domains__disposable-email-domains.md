---
schema: 1
depot: disposable-email-domains/disposable-email-domains
source_readme_sha: e9e8329c1a391086
ecrite_le: 2026-12-22
nature: dataset
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# disposable-email-domains/disposable-email-domains

> **Liste de domaines d'adresses jetables** pour filtrer les inscriptions abusives dans toute application.

## Le problème
Les adresses temporaires servent à créer des comptes factices pour spammer ou abuser d'un service.

## Ce que ça fait vraiment
Fournit un fichier texte de domaines, avec des exemples de vérification dans une dizaine de langages. `verify.py` normalise, trie, dédoublonne et valide selon les suffixes publics. Chaque ajout doit être prouvé par une capture. PyPI l'utilise.

## Comment c'est branché
```mermaid
flowchart TD
  disc["discover_new_domains.py"] --> list["disposable_email_blocklist.conf"]
  list --> verify["verify.py"]
  rules["domain_rules.py"] --> verify
  psl["suffixes publics"] --> verify
  list --> app["Ton application"]
```

## Essayer
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python verify.py --fix
```
Le paquet PyPI s'importe par `from disposable_email_domains import blocklist`.

## Coût et pièges
Gratuit. Comparer aussi les domaines parents, pas seulement le domaine exact ; certains exemples du README (Swift, Java) sont plus naïfs.

## Ce que ce n'est pas
Pas exhaustive, ni toujours à jour : un domaine listé peut ne plus être jetable. Ce n'est pas une vérification d'adresse.

## Alternatives
- mziyut/disposable-email-domains-js : paquet NPM mis à jour chaque semaine.
- rocketlaunchr/anti-disposable-email : paquet Go.

## Pour toi
À adopter pour nettoyer des jeux de données d'utilisateurs ou filtrer une inscription : coût d'intégration quasi nul.

