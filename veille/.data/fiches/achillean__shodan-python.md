---
schema: 1
depot: achillean/shodan-python
source_readme_sha: 548bc88f0395ee36
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [clé d'API, compte à créer, version de Python]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier, dépend d'un SaaS, dernier commit ancien]
verdict: ignorer
---

# achillean/shodan-python

> Client Python et ligne de commande officiels de Shodan, moteur de recherche d'appareils connectés.

## Le problème
Interroger les données de Shodan à la main ne s'automatise pas.
Il faut un client pour l'intégrer à ses outils.

## Ce que ça fait vraiment
Recherche des services exposés, consulte des adresses IP en masse et lit le flux en temps réel.
Gère des alertes réseau, des notifications, le DNS et le téléchargement de données en masse.
La ligne de commande exporte les résultats en CSV ou GeoJSON.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["shodan/__main__.py"] --> HOST["cli/host.py"]
  MAIN --> ALERT["cli/alert.py"]
  HOST --> CLI["shodan/client.py"]
  CLI --> STR["shodan/stream.py"]
  CLI --> EXC["shodan/exception.py"]
```

## Essayer
```bash
pip install shodan
```

## Coût et pièges
Une clé d'API Shodan est nécessaire ; les quotas dépendent de l'offre, non détaillée dans le README.
Licence à vérifier avant redistribution.

## Ce que ce n'est pas
Pas un scanner local : les données viennent du service Shodan.
Explorer des systèmes de tiers engage ta responsabilité légale.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf mission de sécurité ou d'inventaire d'exposition : hors des besoins data et IA courants.

