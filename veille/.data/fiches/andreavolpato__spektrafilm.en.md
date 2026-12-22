# andreavolpato/spektrafilm

> **Physical simulator** of analog film photography from spectral data of film stocks.

## The problem
"Film look" filters imitate the appearance without modelling how films and papers actually behave.

## What it actually does
Starts from a linear or RAW image, simulates negative, print and scan from JSON profiles derived from manufacturer datasheets, with couplers, grain and halation. Provides a napari interface, a Python API and a LUT generator with quality control and OCIO configuration.

## How it is wired
```mermaid
flowchart TD
  A["spektrafilm_gui/app.py"] --> B["runtime/api.py"]
  B --> C["pipeline.py"]
  C --> D["stages/filming.py"]
  D --> E["stages/printing.py"]
  E --> F["stages/scanning.py"]
  G["data/profiles"] --> D
  H["lut_creator/cli.py"] --> B
```

## Trying it
```bash
uvx --python 3.13 --from git+https://github.com/andreavolpato/spektrafilm.git spektrafilm
spektrafilm-lut list film
```

## Cost and gotchas
Python 3.13, not the latest version. About 10 seconds for 6 megapixels, full-resolution export very slow. Controls are poorly documented, napari display is not colour managed.

## What it is not
Not a finished product: an evenings-and-weekends project with a changing API. The code is GPLv3, the JSON profiles and LUTs are CC BY-SA, and the LUTs may not be resold.

## Alternatives
- vkdt: Vulkan implementation of the model, faster.
- ART: LUT bridge to an existing RAW developer.

## For you
Keep an eye on it: a fine example of physical modelling with regression tests, but no direct use in AI or MLOps.
