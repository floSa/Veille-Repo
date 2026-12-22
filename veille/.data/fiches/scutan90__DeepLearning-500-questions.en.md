# scutan90/DeepLearning-500-questions

> **A Chinese-language collection of deep learning questions and answers, for AI interviews.**

## The problem
Revising mathematics, machine learning and vision before an interview requires a plan.
The answers are scattered across courses and articles.

## What it actually does
The chapters go from mathematical foundations to classic networks, detection, segmentation, optimization and deployment.
The content can be read in the browser thanks to docsify.
An English version covers the first four chapters. It also exists as a book.

## How it is wired
```mermaid
flowchart TD
  R["README.md et index.html"] --> C1["ch01 à ch04"]
  C1 --> C8["ch08 détection"]
  C1 --> C9["ch09 segmentation"]
  C8 --> C13["ch13 optimisation"]
  C13 --> C18["ch17-18 déploiement"]
```

## Trying it
No command documented: you read the chapters.

## Cost and gotchas
Reading is free; the printed book is sold on JD.
The text is in Chinese and the last push dates from June 2024.

## What it is not
Not an up-to-date course on LLMs: the outline centres on CNNs, RNNs, GANs and vision.
It is not executable code.

## Alternatives
No alternative repository named in the README.

## For you
Keep an eye on it as a cheat sheet on the fundamentals if you read Chinese; too dated on generative AI to be a main reference.
