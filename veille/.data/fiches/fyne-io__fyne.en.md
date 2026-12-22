# fyne-io/fyne

> **GUI toolkit** in Go for desktop and mobile applications from a single codebase.

## The problem
Making a Go interface for several systems means juggling native libraries.
Code gets duplicated.

## What it actually does
Provides widgets, containers, layouts, themes and data binding.
Desktop, mobile and embedded drivers render the interface.
The `fyne` command packages, installs and prepares the Android and iOS versions.
A mobile simulation mode is available.

## How it is wired
```mermaid
flowchart TD
  APP["app"] --> WID["widget"]
  WID --> CON["container et layout"]
  WID --> CAN["canvas"]
  WID --> THM["theme"]
  CAN --> DRV["driver"]
  DRV --> PNT["internal/painter"]
```

## Trying it
```bash
go get fyne.io/fyne/v2@latest
go mod tidy
go run main.go
go install fyne.io/demo@latest
demo
```

## Cost and gotchas
Go 1.22 or later, a C compiler and the system tools; first compilation on Windows up to 10 minutes.
Publishing on iOS requires a Mac and a developer account.

## What it is not
Not a web or Python solution.
The look is Fyne's own, not that of native components.

## Alternatives
No alternative named in the README.

## For you
Skip it unless your tools are in Go: for a data interface, the Python ecosystem will cost you less.
