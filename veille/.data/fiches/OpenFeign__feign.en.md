# OpenFeign/feign

> Java library that turns an annotated interface into a ready-to-use HTTP client.

## The problem
Hand-writing HTTP clients for REST APIs takes a lot of repetitive code that is hard to test.

## What it actually does
You declare an interface with `@RequestLine`, `@Param`, `@Headers`, and Feign generates the implementation, with URL templates, encoders and decoders (Gson, Jackson, Moshi, JAXB), interceptors, metrics, logging. The transport is swappable (Apache HttpClient, OkHttp, Java 11, Google HTTP). Limited to text-based APIs. RFC 6570 URI options can be enabled through a system property.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  IF["Interface Java annotée"] --> FB["Feign.builder()"]
  FB --> ENC["Encodeurs et décodeurs"]
  FB --> INT["Intercepteurs"]
  FB --> CL["Client : OkHttp, Apache, Java 11"]
  CL --> API["API HTTP"]
```

## Trying it
```xml
<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-core</artifactId>
    <version>??feign.version??</version>
</dependency>
```
```java
GitHub github = Feign.builder()
                     .decoder(new GsonDecoder())
                     .target(GitHub.class, "https://api.github.com");
```

## Cost and gotchas
Free. Real requirement: a JDK (Java 8 or later for Feign 10 and up) and Maven. The version in the XML is a field you must fill in. RFC 6570 operators are disabled by default; `{+x}` does not encode reserved characters.

## What it is not
Not a general HTTP toolbox: it sits on top of OkHttp or Apache. Not for binary APIs.

## Alternatives
- Retrofit: closest relative, a good choice mainly on Android.
- OkHttp, Apache HttpClient: for raw transport, under Feign.
- Jersey, CXF: JAX-RS clients with server-side execution.

## For you
Ignore: a Java library for back-end services; for a Python data or MLOps profile, it brings nothing directly.
