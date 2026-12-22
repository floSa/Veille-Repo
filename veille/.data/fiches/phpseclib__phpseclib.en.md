# phpseclib/phpseclib

> **Cryptography, SSH, SFTP and X.509** in pure PHP, for PHP developers.

## The problem
Speaking SSH or handling certificates in PHP often depends on extensions missing from the server.

## What it actually does
Implements SSH-2, SFTP, X.509, big integers, elliptic curves, RSA, DSA and symmetric ciphers. Several long-term support branches; 4.0 requires PHP 8.1.

## How it is wired
```mermaid
flowchart TD
  net["Net/ SSH2 SFTP"] --> crypt["Crypt/"]
  crypt --> math["Math/ BigInteger"]
  file["File/ ASN1 X509"] --> crypt
  crypt --> exc["Exception/"]
  unit["tests/Unit"] --> crypt
  func["tests/Functional"] --> net
```

## Trying it
```bash
composer require phpseclib/phpseclib:~3.0
```

## Cost and gotchas
Free, MIT license; PHP required. The master branch is unstable, not to be used in production.

## What it is not
Not a command-line client or an SSH server. The API changes from one major branch to the next.

## Alternatives
None named in the README.

## For you
Skip it: only useful in PHP, outside your data stack.
