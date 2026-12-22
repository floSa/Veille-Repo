# apache/hadoop

> **Distributed storage and compute foundation** for teams operating large data volumes.

## The problem
Data too large for one machine requires distributed storage and task scheduling.

## What it actually does
The repository tree contains HDFS, the YARN scheduler, the RPC transport and a native client.
Connectors open up cloud object stores such as Google, Tencent or Huawei.
The README lists no features: it only deals with cryptography.

## How it is wired
```mermaid
flowchart TD
  USER["Utilisateur"] --> GCS["GoogleHadoopFileSystem.java"]
  GCS --> ADP["GoogleCloudStorage.java"]
  NN["NameNode"] --> SPS["StoragePolicySatisfyManager.java"]
  NN --> RET["NNStorageRetentionManager.java"]
  RPC["ProtobufRpcEngine2.java"] --> HDR["ProtobufRpcEngine.proto"]
```

## Trying it
No command documented in the README, which points to the site and wiki.

## Cost and gotchas
Real requirement: Java and a cluster. Heavy to operate; cryptographic software may be subject to export restrictions.

## What it is not
Not an interactive database.
Not a tool to launch on a laptop without configuration.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: knowing HDFS and YARN remains useful for existing platforms, less so for a new project.
