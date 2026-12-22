# apache/maven

> **Build tool** and Java project management based on a POM file.

## The problem
Without it, a Java project's dependencies, compilation and reports are handled by hand.

## What it actually does
Reads the project object model (POM), resolves dependencies from local and remote repositories.
Runs the build through plugins, and also handles reports and documentation.
The master branch is preparing 4.1.x.

## How it is wired
```mermaid
flowchart TD
  cli["CLIManager.java"] --> ses["MavenSession.java"]
  cli --> plug["DefaultMavenPluginManager.java"]
  ses --> art["ArtifactResolver.java"]
  plug --> dep["DependencyResolver.java"]
  dep --> local["DefaultLocalRepositoryManager.java"]
  dep --> remote["RemoteRepository.java"]
```

## Trying it
To build Maven from source:
```bash
mvn -DdistributionTargetDir="$HOME/app/maven/apache-maven-4.1.x-SNAPSHOT" clean package
```

## Cost and gotchas
Free, Apache-2.0. Compiling requires Java 17 or later and Maven 3.9.0 or later.

## What it is not
It is not a tool for Python projects.
The repository is Maven's code, not a user guide.

## Alternatives
None named in the README.

## For you
Skip as a watch topic: useful only if you touch a Java stack such as Spark, and you would already have it.
