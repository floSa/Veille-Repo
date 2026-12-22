---
schema: 1
depot: DeMoYao100/byrFileShare
source_readme_sha: 61934d0b61109dee
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [version de Python, Node]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# DeMoYao100/byrFileShare

> **Disque réseau chiffré** avec clé matérielle, où le serveur ne lit pas les fichiers.

## Le problème
Un stockage classique laisse l'hébergeur accéder aux données.

## Ce que ça fait vraiment
Interface Vue et Electron, client Python local qui chiffre avec une clé par fichier.
Échange DH et certificats avec le serveur, qui stocke en SQLite.
Partage de fichiers et authentification par mot de passe et clé matérielle.

## Comment c'est branché
```mermaid
flowchart TD
  VP["PanView.vue"] --> CC["client.py"]
  CC --> CY["EncryptFile.py"]
  CC --> CV["CA_verify.py"]
  CC --> CN["conn.py"]
  CN --> SS["server.py"]
  SS --> SV["services.py"]
  SV --> SD["db.py"]
```

## Essayer
```bash
pip install -r requirements.txt
python db.py
mkdir storage tmp
python server.py
python client.py
npm install
npm run serve
```

## Coût et pièges
Python 3.9+ et Node, plus un U-Key matériel. Le protocole est maison. Documentation en chinois, sans licence.

## Ce que ce n'est pas
Ce n'est pas un produit audité : les garanties annoncées ne sont pas vérifiées ici.
À ne pas utiliser pour des données sensibles sur la seule foi du README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : projet académique à cryptographie maison, sans licence.

