---
schema: 1
depot: mikumifa/cppTickerBuy
source_readme_sha: 2b55c63c23574fe9
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# mikumifa/cppTickerBuy

> **Assistant d'achat** de billets Allcpp avec interface Gradio, pour les visiteurs de conventions chinoises.

## Le problème
Les billets très demandés partent en quelques secondes, trop vite pour un achat manuel.

## Ce que ça fait vraiment
Récupère événements, billets et acheteurs, puis génère une configuration.
Lance des tentatives d'achat minutées ou répétées, avec synchronisation d'horloge NTP.
Affiche les commandes et leur QR code de paiement, et notifie via PushPlus ou Server酱.

## Comment c'est branché
```mermaid
flowchart TD
  App["main.py"] --> Set["tab/settings.py"]
  App --> Go["tab/go.py"]
  Set --> Req["CppRequest.py"]
  Req --> Ck["CookieManager.py"]
  Ck --> KV["KVDatabase.py"]
  Go --> Clk["TimeService.py"]
```

## Essayer
Aucune commande d'installation dans le README. On télécharge `cppTickerBuy.zip` pour Windows. En source, `main.py` accepte l'option :
```bash
--share
```

## Coût et pièges
Demande un compte Allcpp. L'achat automatisé peut enfreindre les conditions de la plateforme et faire bloquer le compte. Le projet est archivé.

## Ce que ce n'est pas
Pas un billet garanti ni un outil de revente : le README interdit d'en tirer profit. Le manuel d'utilisation n'est pas rédigé.

## Alternatives
- Koileo/ticket_for_allcpp : permet de lancer plusieurs billets en même temps.

## Pour toi
Ignorer : robot de billetterie archivé, sans valeur data et juridiquement fragile.

