---
schema: 1
depot: seriyps/mtproto_proxy
source_readme_sha: 519ed161a1f0c286
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# seriyps/mtproto_proxy

> **Proxy MTProto en Erlang pour accéder à Telegram là où il est filtré.**

## Le problème
Certains réseaux bloquent Telegram et détectent les proxys par inspection des paquets.

## Ce que ça fait vraiment
Relaie les clients Telegram vers les centres de données, avec multiplexage.
Propose des protocoles à taille aléatoire et faux TLS, avec redirection vers un vrai site HTTPS.
Applique limites de connexions, listes blanches et noires, secrets par domaine.

## Comment c'est branché
```mermaid
flowchart TD
  APP["mtproto_proxy_app.erl"] --> H["mtp_handler.erl"]
  H --> FT["mtp_fake_tls.erl"]
  H --> OBF["mtp_obfuscated.erl"]
  H --> POL["mtp_policy.erl"]
  H --> DCP["mtp_dc_pool.erl"]
  DCP --> DC["mtp_down_conn.erl"]
```

## Essayer
```bash
docker run -d --network=host seriyps/mtproto-proxy
```

## Coût et pièges
Gratuit, mais il faut un serveur. Change le secret par défaut. En mode `sni`, la redirection peut relayer n'importe quel trafic HTTPS ou boucler sur elle-même.

## Ce que ce n'est pas
Ce n'est pas un VPN généraliste ni une garantie de confidentialité : le README déconseille Telegram pour les sujets sensibles.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Ignorer, car c'est un outil de réseau pour messagerie, sans apport à la data ou l'IA.

