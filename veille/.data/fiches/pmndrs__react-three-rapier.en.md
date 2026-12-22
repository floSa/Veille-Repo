# pmndrs/react-three-rapier

> Binding between the Rapier physics engine and react-three-fiber, for web 3D.

## The problem
Adding physics to a React Three scene requires wiring up the engine by hand.

## What it actually does
According to the code: Physics creates the world, RigidBody and the colliders register objects in it.
Hooks give access to the world and to joints; an Attractor addon adds forces.

## How it is wired
```mermaid
flowchart TD
  H["hooks.ts"] --> P["Physics.tsx"]
  J["joints.ts"] --> R["RigidBody.tsx"]
  M["MeshCollider.tsx"] --> A["AnyCollider.tsx"]
  I["InstancedRigidBodies.tsx"] --> R
  AT["Attractor.tsx"] --> P
  D["demo/App.tsx"] --> P
```

## Trying it
No documented command: the root README only contains a path to the package README.

## Cost and gotchas
React Three project required. Installation not documented here.

## What it is not
Not a physics engine in itself: Rapier does the computing.

## Alternatives
None named in the README.

## For you
Skip it: web 3D, outside the data and MLOps scope.
