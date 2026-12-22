# SimplifyJobs/Summer2027-Internships

> **An up-to-date list of summer 2027 tech internships, mostly in North America.**

## The problem
Internship openings close within days and are scattered across hundreds of sites.

## What it actually does
The README sorts listings by category: software, product, data and AI, quantitative, hardware.
They come from community issues and automated collection.
Python scripts regenerate the lists and archive past seasons.

## How it is wired
```mermaid
flowchart TD
  I["Issues"] --> G["github.py"]
  G --> CMD["commands.py"]
  CMD --> L["listings.py"]
  L --> CAT["category.py"]
  CAT --> GEN["readme_generator.py"]
  GEN --> R["README.md"]
```

## Trying it
No command documented: you browse the list and filter with the browser's search.

## Cost and gotchas
Free. Several links point to Simplify's commercial services.
Some listings require US citizenship or do not sponsor visas.

## What it is not
These are not permanent job openings.
No licence is declared.

## Alternatives
No external alternative repo named; the README points to a separate new-graduate list.

## For you
Skip unless you are looking for an internship in North America; the data and AI category is then a good entry point.
