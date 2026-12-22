---
schema: 1
depot: bbepis/XUnity.AutoTranslator
source_readme_sha: 9d729bbcc58290f4
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# bbepis/XUnity.AutoTranslator

> Plugin de traduction automatique ou manuelle des textes de jeux Unity, pour joueurs.

## Le problème
Beaucoup de jeux Unity n'existent que dans une langue que le joueur ne lit pas.

## Ce que ça fait vraiment
Intercepte les textes affichés et les envoie à un service de traduction, ou applique des fichiers manuels.
S'installe seul via ReiPatcher ou avec BepInEx, MelonLoader, IPA, UnityInjector.
Met en cache les résultats et se coupe en cas de rafale de requêtes.
Accepte des traducteurs tiers, dont des modèles de langage locaux via Ollama.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["AutoTranslator.cs"] --> TR["src/Translators"]
  CORE --> RR["XUnity.ResourceRedirector"]
  CORE --> COM["XUnity.Common"]
  HAR["0Harmony.dll"] --> CORE
  BEP["BepInEx"] --> CORE
```

## Essayer
Aucune commande documentée : extraire l'archive publiée dans le dossier du jeu.

## Coût et pièges
Services sans clé gratuits mais instables ; les API officielles (Google, Azure, DeepL) se facturent au-delà d'un quota.
Les textes du jeu partent sur internet, et l'auteur décline toute responsabilité sur les frais.

## Ce que ce n'est pas
Pas une localisation de qualité ni un outil hors ligne par défaut.
Certains moteurs de texte sont désactivés tant qu'on ne les active pas dans la configuration.

## Alternatives
Aucun plugin concurrent nommé dans le README.

## Pour toi
À ignorer : les garde-fous anti-rafale sont instructifs, mais l'objet reste le modding de jeux.

