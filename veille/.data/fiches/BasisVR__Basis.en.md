# BasisVR/Basis

> **Unity framework for creating networked social VR games.**

## The problem
Building the networking, voice, avatars and multi-headset support of a shared VR world takes months.
Closed platforms limit modifications.

## What it actually does
Provides Unity 6 client packages and a .NET server sharing the network protocol.
Supports OpenXR and SteamVR, including Quest, and a WebGPU browser version.
The README states that no generative AI is embedded, only small local models.

## How it is wired
```mermaid
flowchart TD
  PKG["Basis/Packages"] --> NC["BasisNetworkCore"]
  NC --> NS["BasisNetworkServer"]
  CB["Contrib - auth et crypto"] --> NS
  ST["BasisServerTests"] --> NS
  GT["Tools/GpuTests"] --> PKG
```

## Trying it
```bash
git clone https://github.com/BasisVR/Basis.git
```
Open with Unity, load the `Initialisation` scene and run.

## Cost and gotchas
Requires Unity 6; the web version needs WebGPU and Memory64, with no voice or VR.
The WebSocket transport is a separate package; the README announces MIT but GitHub does not identify the license.

## What it is not
Not a ready-to-use social world.
Third-party components have their own licenses and trademarks.

## Alternatives
None named in the README.

## For you
Skip it: VR development in Unity is outside your scope.
