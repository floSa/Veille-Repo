# opencv/opencv_contrib

> **Extra OpenCV modules**, for those who need functions not included in the official distribution.

## The problem
Some vision algorithms are too recent or unstable to enter OpenCV.

## What it actually does
Each module lives in `modules/` (gapi, ximgproc, xfeatures2d, sfm, cvv) with its own CMakeLists.
They are added to the OpenCV build through `OPENCV_EXTRA_MODULES_PATH`.
A module that becomes mature and popular migrates to the central repository.

## How it is wired
```mermaid
flowchart TD
  VAR["OPENCV_EXTRA_MODULES_PATH"] --> CM["CMakeLists.txt par module"]
  CM --> GAPI["modules/gapi"]
  CM --> XIMG["modules/ximgproc"]
  CM --> XF["modules/xfeatures2d"]
  CM --> SFM["modules/sfm"]
```

## Trying it
```bash
cmake -DOPENCV_EXTRA_MODULES_PATH=<opencv_contrib>/modules <opencv_source_directory>
make -j5
```

## Cost and gotchas
You must build OpenCV with the sources of both repositories, aligned on the same branch.
`BUILD_opencv_*` lets you exclude unneeded modules.

## What it is not
The APIs are not stable and the modules are less tested.
It is not the standard OpenCV distribution.

## Alternatives
No alternative named in the README.

## For you
Watch: useful in computer vision when a function is missing from OpenCV, at the price of a build to maintain.
