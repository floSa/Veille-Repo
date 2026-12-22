# DeMoYao100/byrFileShare

> **Encrypted network drive** with a hardware key, where the server does not read the files.

## The problem
Conventional storage lets the host access the data.

## What it actually does
Vue and Electron interface, local Python client that encrypts with one key per file.
DH exchange and certificates with the server, which stores in SQLite.
File sharing and authentication by password and hardware key.

## How it is wired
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

## Trying it
```bash
pip install -r requirements.txt
python db.py
mkdir storage tmp
python server.py
python client.py
npm install
npm run serve
```

## Cost and gotchas
Python 3.9+ and Node, plus a hardware U-Key. The protocol is home-grown. Documentation in Chinese, no license.

## What it is not
It is not an audited product: the announced guarantees are not verified here.
Do not use it for sensitive data on the sole basis of the README.

## Alternatives
No alternative named in the README.

## For you
Skip: academic project with home-grown cryptography, no license.
