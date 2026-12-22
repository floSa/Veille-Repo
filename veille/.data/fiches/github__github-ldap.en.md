# github/github-ldap

> **Ruby gem** that simplifies Net::LDAP for authenticating users against a directory.

## The problem
Net::LDAP is low-level: checking a password or a group takes a lot of code.

## What it actually does
Is configured with host, port, encryption and identifier attribute.
Verifies a login with `valid_login?` and group membership with `is_member?`.
Takes advantage of the virtual attributes of some servers.
The tests cover the classic, Active Directory and recursive variants.

## How it is wired
```mermaid
flowchart TD
  spec["github-ldap.gemspec"] --> entry["lib/github/ldap.rb"]
  entry --> lib["lib/github"]
  tests["test/domain_test.rb"] --> lib
  sup["test/support"] --> tests
  ci["script/cibuild-openldap"] --> sup
```

## Trying it
```bash
gem install github-ldap
```

## Cost and gotchas
Requires Ruby and an LDAP server. Encryption is disabled by default: turn it on (`ssl` or `tls`).
Administrator credentials are recommended.

## What it is not
Neither an LDAP server nor an identity provider.
Nothing for Python: the gem is Ruby-only.

## Alternatives
None cited in the README.

## For you
Skip: Ruby only, outside a Python data stack.
