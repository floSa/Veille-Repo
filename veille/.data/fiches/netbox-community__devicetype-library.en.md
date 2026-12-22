# netbox-community/devicetype-library

> **YAML definitions** of network hardware by manufacturer, to feed a NetBox inventory.

## The problem
Entering every equipment model by hand, with its ports and height, is slow and error-prone.

## What it actually does
One YAML file describes each device, module or rack type.
Required fields (manufacturer, model, slug, height) and components are checked by schemas.
Pytest, pre-commit and GitHub Actions validate contributions; front-panel images accompany some models.

## How it is wired
```mermaid
flowchart TD
  A["device-types"] --> S["schema/devicetype.json"]
  B["module-types"] --> S
  C["rack-types"] --> S
  E["elevation-images"] --> A
  S --> T["tests/definitions_test.py"]
  H[".pre-commit-config.yaml"] --> T
  J["scripts/fix-slugs.py"] --> A
```

## Trying it
```bash
python3 -m venv venv
pip install -r requirements.txt
pre-commit install
```
These commands are for contributing; importing into NetBox is done with the Device-Type-Library-Import script.

## Cost and gotchas
Free (CC0), but a NetBox instance is required. The README's module example writes `attribute_date` where the announced field is `attribute_data`.

## What it is not
Not an inventory tool or network discovery: only templates. Coverage depends on contributions.

## Alternatives
- netbox-community/Device-Type-Library-Import: a complement for importing, not a replacement.

## For you
Irrelevant outside network infrastructure management; useful as a structured dataset only if you model hardware.
