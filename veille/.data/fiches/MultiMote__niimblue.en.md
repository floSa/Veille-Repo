# MultiMote/niimblue

> Web application to design and print labels on NIIMBOT printers, over Bluetooth or USB.

## The problem
NIIMBOT label printers go through a proprietary mobile app. There is no free editor in the browser.

## What it actually does
Label editor in the browser, preview with post-processing algorithms, saving and import/export, ZPL import. Bluetooth or USB connection. Data stays in the browser. Standalone Android (Capacitor) and Windows (Tauri) apps.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.

```mermaid
flowchart LR
    A["Éditeur d'étiquettes"] --> B["Aperçu et post-traitement"]
    B --> C["NiimBlueLib"]
    C --> D["Bluetooth ou USB"]
    D --> E["Imprimante NIIMBOT"]
    A --> F["Stockage navigateur"]
```

## Trying it
```bash
git clone https://github.com/MultiMote/niimblue.git
npm i
npm run dev
npm run build
```

## Cost and gotchas
Free. A NIIMBOT printer is required. HTTPS is mandatory outside localhost for Bluetooth or USB.

## What it is not
Not multi-brand software. Not a service: public instances exist but the README guarantees nothing about them. Protocol described as "the most complete", with no measurement provided.

## Alternatives
No alternative named in the README.

## For you
Outside the data/AI/MLOps scope; keep it aside if you own a NIIMBOT, otherwise ignore without regret.
