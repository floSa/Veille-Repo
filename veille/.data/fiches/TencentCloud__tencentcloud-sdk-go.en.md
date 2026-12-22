# TencentCloud/tencentcloud-sdk-go

> **Official Go SDK** for calling Tencent Cloud APIs, product by product.

## The problem
Calling a cloud API by hand forces you to sign requests and handle credentials, errors and rate limits.

## What it actually does
Generated code: one subfolder per product with requests and responses, backed by `common` for credentials (six methods), TC3 signing, retries, proxy, region failover and a generic client. Installation product by product.

## How it is wired
```mermaid
flowchart TD
  EX["examples"] --> PROD["tencentcloud/vm et autres produits"]
  PROD --> COM["tencentcloud/common"]
  EXC["examples/common"] --> COM
  TST["testing/integration"] --> COM
  DOC["products.md"] --> PROD
```

## Trying it
```bash
go get -v -u github.com/tencentcloud/tencentcloud-sdk-go/tencentcloud/common
go get -v -u github.com/tencentcloud/tencentcloud-sdk-go/tencentcloud/cvm
```

## Cost and gotchas
SDK under Apache-2.0, services billed. You need SecretID and SecretKey, and must activate some products. Retries are disabled by default; EOF errors can occur with keep-alive.

## What it is not
It is not a multi-cloud client. Messages come back in Chinese by default, and English is not supported everywhere.

## Alternatives
None cited in the README.

## For you
Skip it unless your employer hosts on Tencent Cloud: without that provider, the SDK has no use.
