# exiftool/exiftool

> **Reading and writing the metadata** of a very large number of file formats, on the command line.

## The problem
Metadata of images, videos and documents is buried in formats that all differ.

## What it actually does
Perl script and modules that read, write and create EXIF, GPS, IPTC, XMP and maker notes.
Works without installation from the unpacked folder.
Argument and configuration files to convert and define tags.

## How it is wired
```mermaid
flowchart TD
  cli["exiftool"] --> core["lib/Image/ExifTool.pm"]
  core --> mods["lib/Image/ExifTool"]
  core --> args["arg_files"]
  core --> conf["config_files"]
  core --> fmt["fmt_files"]
  tests["t"] --> cli
```

## Trying it
```bash
./exiftool t/images/ExifTool.jpg
perl Makefile.PL
make test
```

## Cost and gotchas
Perl 5.004 or later; some formats require optional modules. Under the same terms as Perl, Artistic or GPL, according to the README.

## What it is not
It is not an image editor.
Not all formats are writable: many are read-only.

## Alternatives
None named in the README.

## For you
Adopt it to audit and clean the metadata of an image corpus before training, especially GPS positions.
