# bmdhacks/malisx2

> **Vulkan driver for Arm Mali GPUs, loaded by Android emulators in place of the system one.**

## The problem
The Mali drivers shipped with phones limit the performance and features of emulators.

## What it actually does
Talks to Arm's kbase kernel driver, on Mali v7 and v9 to v12 architectures, with Vulkan 1.1 to 1.3. Designed first for ARMSX2, it also serves Dolphin, Eden or Vita3K-Plus. Shaders go through Mesa's compiler. An unimplemented entry point logs and fails.

## How it is wired
```mermaid
flowchart TD
  ICD["mali_icd.c"] --> DEV["mali_device.c"]
  DEV --> CMD["mali_cmd_buffer.c"]
  CMD --> Q["mali_queue.c"]
  Q --> CSF["csf.c"]
  Q --> JM["jm.c"]
  DEV --> PIPE["mali_pipeline.c"]
  PIPE --> COMP["mali_compiler.c"]
```

## Trying it
```bash
meson setup build
ninja -C build
```

## Cost and gotchas
You need the Mesa sources at the pinned commit, meson, rustc, bindgen and, for some shaders, LLVM. Boards with only Panthor or Panfrost are not covered.

## What it is not
It is not a compute driver for inference: the target is emulator rendering. Mali G71, G72 and architecture 13 are not served.

## Alternatives
None named in the README.

## For you
Skip, as it targets console emulation and brings nothing to model training or inference.
