# adrianhajdin/aora

> Companion code for a video tutorial: a React Native mobile app for sharing videos.

## The problem
Learning to assemble a mobile app with authentication and a backend.

## What it actually does
An Expo app: email sign-up, video feed, search, publishing and profile.
The backend is Appwrite.
Styles in NativeWind and animations with Animatable.

## How it is wired
```mermaid
flowchart TD
  RL["app/_layout.jsx"] --> TB["app/(tabs)"]
  RL --> AU["app/(auth)"]
  RL --> GP["GlobalProvider.js"]
  GP --> AW["lib/appwrite.js"]
  TB --> UA["useAppwrite.js"]
  UA --> AW
  TB --> VC["VideoCard.jsx"]
```

## Trying it
```bash
git clone https://github.com/adrianhajdin/aora.git
cd aora
npm install
npm start
```

## Cost and gotchas
Node, Expo Go and an Appwrite project to create. No licence declared.

## What it is not
Not a product or a maintained template: course material frozen since 2024.

## Alternatives
None named in the README.

## For you
Skip: a mobile tutorial with no licence, outside data and MLOps.
