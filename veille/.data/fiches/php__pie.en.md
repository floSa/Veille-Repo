# php/pie

> Official PHP extension **installer**, successor to PECL, used much like Composer.

## The problem
PECL is deprecated.
Compiling and enabling a PHP extension by hand is repetitive.

## What it actually does
Resolves the package and its dependencies, downloads the sources, compiles with `phpize`, installs and enables.
On Windows, it uses precompiled DLLs.
Detects a project's missing extensions and can install several at once.

## How it is wired
```mermaid
flowchart TD
  A["bin/pie"] --> B["InstallCommand.php"]
  B --> E["src/ComposerIntegration"]
  E --> G["src/Downloading"]
  G --> H["Building/UnixBuild.php"]
  H --> I["Installing/UnixInstall.php"]
  I --> J["Installing/Ini"]
```

## Trying it
```bash
curl -fL --output /tmp/pie.phar https://github.com/php/pie/releases/latest/download/pie.phar \
  && gh attestation verify --owner php /tmp/pie.phar \
  && sudo mv /tmp/pie.phar /usr/local/bin/pie \
  && sudo chmod +x /usr/local/bin/pie
pie install asgrim/example-pie-extension
```

## Cost and gotchas
Free. PHP 8.1 minimum to run PIE; installation may require administrator rights.
In a non-interactive environment, specify `--select` for each missing extension.

## What it is not
Does not install PHP libraries into a project: that is Composer's job.

## Alternatives
None named in the README apart from PECL, which is deprecated.

## For you
Skip it outside PHP: the tool only manages extensions for that language.
