# actions/runner-images

> **Sources and inventory of the VM images of the GitHub Actions and Azure Pipelines runners.**

## The problem
Without an inventory, you do not know which tools and versions run on a hosted runner, and when they change.

## What it actually does
Contains the scripts that build the Ubuntu, Windows and macOS images, lists the software of each and announces deprecations and `-latest` migrations. The images are updated every week.

## How it is wired
```mermaid
flowchart TD
  GEN["GenerateResourcesAndImage.ps1"] --> AZ["CreateAzureVMFromPackerTemplate.ps1"]
  AZ --> B["build-image.ps1"]
  B --> SR["SoftwareReport.psm1"]
  SR --> D["DifferenceCalculator.psm1"]
  D --> R["create-release.ps1"]
```

## Trying it
No command documented in the README, which points to the build instructions.

## Cost and gotchas
Reading is free; building an image is done on Azure, at your expense. `-latest` changes OS gradually: pin the version if needed.

## What it is not
Not the Actions engine nor the runner software. The builds are not reproducible from a tag.

## Alternatives
None named in the README.

## For you
A reference to consult when an ML project's CI breaks without a code change: the cause is often an image update.
