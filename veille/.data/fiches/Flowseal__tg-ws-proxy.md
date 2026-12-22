---
schema: 1
depot: Flowseal/tg-ws-proxy
source_readme_sha: d5bc598abc6dd592
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Flowseal/tg-ws-proxy

> **Proxy MTProto local** qui fait passer Telegram Desktop par WebSocket.

## Le problème
Telegram Desktop est lent ou charge mal les médias sur certains réseaux.

## Ce que ça fait vraiment
Écoute sur `127.0.0.1:1443`, repère le centre de données visé et relaie le trafic chiffré en WebSocket TLS.
Si le WebSocket échoue, il bascule sur un proxy Cloudflare ou une connexion TCP directe.
Une application en barre système gère réglages, journaux et mises à jour.

## Comment c'est branché
```mermaid
flowchart TD
  tg["Telegram Desktop"] --> proxy["proxy/tg_ws_proxy.py"]
  tray["utils/tray_common.py"] --> proxy
  proxy --> ws["proxy/raw_websocket.py"]
  ws --> dc["Telegram DC"]
  proxy --> cf["proxy/cf_h2.py"]
  proxy --> conf["proxy/config.py"]
```

## Essayer
Aucune commande dans le README : télécharger l'exécutable de la page des releases, puis choisir « Открыть в Telegram » dans le menu de la barre système.

## Coût et pièges
Gratuit. README en russe. Des antivirus signalent l'exécutable à cause de son empaquetage, et le README conseille de les désactiver : prudence.
Sous Linux, AppIndicator est requis.

## Ce que ce n'est pas
Pas un VPN : seul Telegram est concerné.
Pas un proxy partagé ni un service hébergé ; il tourne sur le poste.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil réseau propre à Telegram, sans lien avec la data ou l'IA, et dont le binaire demande de la méfiance.

