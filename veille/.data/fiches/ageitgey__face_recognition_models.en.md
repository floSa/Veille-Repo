# ageitgey/face_recognition_models

> dlib **model files** packaged for the Python face_recognition library.

## The problem
The face_recognition library needs large pre-trained weights. Distributing them in a separate package avoids handling them by hand.

## What it actually does
The package contains four dlib model files and functions in `__init__.py` that return their path. The models were created by Davis King and placed in the public domain or under CC0 1.0.

## How it is wired
```mermaid
flowchart TD
  setup["setup.py"] --> init["__init__.py : chemins"]
  init --> resnet["dlib_face_recognition_resnet_model_v1.dat"]
  init --> mmod["mmod_human_face_detector.dat"]
  init --> s5["shape_predictor_5_face_landmarks.dat"]
  init --> s68["shape_predictor_68_face_landmarks.dat"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Last push in 2022. The conditions under which the training data was collected are not documented here.

## What it is not
It is not a face recognition library: only the weights are provided, the detection code is in `face_recognition`.

## Alternatives
None named in the README.

## For you
Skip as a direct use: it is a dependency of face_recognition, with no recent upkeep, and any facial use requires a legal framework.
