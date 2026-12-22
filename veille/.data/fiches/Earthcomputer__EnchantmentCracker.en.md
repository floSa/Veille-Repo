# Earthcomputer/EnchantmentCracker

> **Minecraft tool** that recovers the XP seed so you can choose your enchantments.

## The problem
The enchantments offered by the game seem random and cost experience.

## What it actually does
You enter what the enchanting table shows; the program deduces the seed.
It then predicts the results from its item and enchantment tables.
The computation exists in Java and native code, with a translated Swing interface.

## How it is wired
```mermaid
flowchart TD
  win["EnchCrackerWindow.java"] --> abs["AbstractSingleSeedCracker.java"]
  abs --> jv["JavaSingleSeedCracker.java"]
  abs --> nat["NativeSingleSeedCracker.java"]
  jv --> rnd["SimpleRandom.java"]
  win --> ench["Enchantments.java"]
  ench --> items["Items.java"]
```

## Trying it
```bash
git clone https://github.com/Earthcomputer/EnchantmentCracker
cd EnchantmentCracker
./gradlew build
```

## Cost and gotchas
Free; Java required. The manipulation is error-prone, and tutorials may be out of date compared with the interface.

## What it is not
It is not a security tool: it only targets the game's random generator.
On a server, its use may be forbidden.

## Alternatives
- clientcommands: mod recommended by the author, less error-prone.

## For you
Skip it, unless you are curious about reconstructing a pseudo-random generator.
