# OkHttpLoggerInterceptor

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
![Android](https://img.shields.io/badge/Android-API%2021%2B-green)
![Version](https://img.shields.io/badge/source%20version-2.0.0-blue)

An Android networking diagnostic library that integrates with OkHttp to present HTTP request and response information in a consistent, readable format. Written in Kotlin and usable from both Kotlin and Java, it centralizes network logging without requiring logging code in every API call.

Use it with direct OkHttp requests, Retrofit services, or existing networking wrappers such as `ServiceHandler`.

> **Development status:** This guide describes the current 2.0.0 source configuration, not a verified public Maven release. Use development builds and non-sensitive test data only until redaction and bounded body logging are implemented.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Logging levels](#logging-levels)
- [Example output](#example-output)
- [Retrofit integration](#retrofit-integration)
- [Legacy ServiceHandler integration](#legacy-servicehandler-integration)
- [Interceptor ordering](#interceptor-ordering)
- [Security and limitations](#security-and-limitations)
- [Troubleshooting](#troubleshooting)
- [Development and testing](#development-and-testing)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

- Centralized HTTP diagnostics through the OkHttp interceptor API.
- Four configurable logging levels.
- Structured output containing HTTP method, endpoint, status and elapsed time.
- Request headers and request/response payload diagnostics, depending on level.
- JSON normalization with Gson and fallback for non-JSON text.
- Timber integration and long-message chunking (2,000 characters per chunk).
- Response inspection through OkHttp's peek API rather than directly consuming the original response body.
- No logging work by this interceptor when the level is `NONE`.

## Requirements

| Component | Current source configuration |
| --- | --- |
| Android | minSdk 21; compileSdk 35 |
| Java / Kotlin JVM target | 17 |
| Kotlin | 2.0.21 |
| Android Gradle Plugin | 8.9.1 |
| OkHttp | 4.10.0 |
| Timber | 5.0.1 |
| Gson | 2.10 |
| Retrofit (optional integration) | 2.9.0 |

These are the repository's configured versions, not a certified compatibility matrix. Other OkHttp versions, including 5.x, require validation. This is an Android library, not currently a standalone JVM logging library.

## Installation

### Option A: Build and publish locally

Clone the repository:

```bash
git clone https://github.com/Chivorns/OkHttpLoggerInterceptor.git
cd OkHttpLoggerInterceptor
./gradlew :okhttp-logger-interceptor:publishToMavenLocal
```

On Windows use `gradlew.bat` instead of `./gradlew`. The current build applies an external publishing script; signing or publishing configuration may be required. Review that script before running it. A successful local publication is required before using the coordinates below.

In your consuming project's `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        mavenLocal()
    }
}
```

For Groovy `settings.gradle`, the same repository calls can be used. Merge them into your existing repository block. Use Maven Local only for local development; prefer a verified remote repository for reproducible CI builds.

**Kotlin DSL (`build.gradle.kts`)**

```kotlin
dependencies {
    implementation("com.github.chivorns:okhttp-logger-interceptor:2.0.0")
    implementation("com.squareup.okhttp3:okhttp:4.10.0")
    implementation("com.jakewharton.timber:timber:5.0.1")
    implementation("com.google.code.gson:gson:2.10")
}
```

**Groovy (`build.gradle`)**

```groovy
dependencies {
    implementation 'com.github.chivorns:okhttp-logger-interceptor:2.0.0'
    implementation 'com.squareup.okhttp3:okhttp:4.10.0'
    implementation 'com.jakewharton.timber:timber:5.0.1'
    implementation 'com.google.code.gson:gson:2.10'
}
```

The library currently declares these dependencies as `compileOnly`, so the consuming application must supply the runtime dependencies explicitly. Retrofit is only needed if your application uses Retrofit.

### Option B: Include the source module

Copy the `okhttp-logger-interceptor` module into your project, review its build script and remove the external publishing configuration if you do not need publishing. Include the module in settings:

```kotlin
include(":okhttp-logger-interceptor")
```

Use `implementation(project(":okhttp-logger-interceptor"))` in Kotlin DSL or `implementation project(':okhttp-logger-interceptor')` in Groovy, instead of the Maven coordinate. Keep the runtime dependencies above.

## Quick start

Add Internet permission to the app manifest:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

Initialize Timber once in your existing Application class. For example:

```kotlin
override fun onCreate() {
    super.onCreate()
    if (BuildConfig.DEBUG) Timber.plant(Timber.DebugTree())
}
```

Java equivalent:

```java
@Override
public void onCreate() {
    super.onCreate();
    if (BuildConfig.DEBUG) Timber.plant(new Timber.DebugTree());
}
```

Import `timber.log.Timber` and use the consuming application's `BuildConfig`. Register your Application in the manifest if not already registered. Do not plant duplicate trees.

### Kotlin

```kotlin
import com.chivorn.okhttp.logger.interceptor.OkHttpLoggerInterceptor
import okhttp3.OkHttpClient

val logger = OkHttpLoggerInterceptor().setLevel(
    if (BuildConfig.DEBUG) OkHttpLoggerInterceptor.Level.HEADERS
    else OkHttpLoggerInterceptor.Level.NONE
)
val client = OkHttpClient.Builder()
    .addInterceptor(logger)
    .build()
```

### Java

```java
import com.chivorn.okhttp.logger.interceptor.OkHttpLoggerInterceptor;
import okhttp3.OkHttpClient;

OkHttpLoggerInterceptor logger = new OkHttpLoggerInterceptor()
        .setLevel(BuildConfig.DEBUG
                ? OkHttpLoggerInterceptor.Level.HEADERS
                : OkHttpLoggerInterceptor.Level.NONE);
OkHttpClient client = new OkHttpClient.Builder()
        .addInterceptor(logger)
        .build();
```

Reuse the client rather than constructing one for every call. These examples assume an application with `BuildConfig` generation enabled. Enable logging only in controlled development environments using synthetic data.

### Execute a request

Run synchronous calls on a background thread, never on Android's main thread.

```kotlin
val request = okhttp3.Request.Builder()
    .url("https://example.com/api/products")
    .get()
    .build()
client.newCall(request).execute().use { response ->
    val result = response.body?.string()
    // Handle HTTP status and result.
}
```

```java
okhttp3.Request request = new okhttp3.Request.Builder()
        .url("https://example.com/api/products")
        .get()
        .build();
try (okhttp3.Response response = client.newCall(request).execute()) {
    String result = response.body() != null ? response.body().string() : null;
    // Handle HTTP status and result.
}
```

The example URL is illustrative; replace it with a controlled test endpoint. Java callers must handle or declare IOException.

## Logging levels

The following table describes actual current behavior, which differs from OkHttp's official logging interceptor.

| Level | Endpoint / status / duration | Request headers | Request body | Response body |
| --- | --- | --- | --- | --- |
| `NONE` (default) | No | No | No | No |
| `BASIC` | Yes | No | Yes | No |
| `HEADERS` | Yes | Yes | Yes | Yes |
| `BODY` | Yes | Yes | Yes | Yes |

Fields are included when available. Response headers are not currently printed. `HEADERS` and `BODY` currently have equivalent output. Even `BASIC` can expose sensitive data and performs response peeking internally. Do not treat it as a privacy-safe level.

Change the level using `logger.setLevel(OkHttpLoggerInterceptor.Level.NONE)` in either language. The interceptor captures the level at the beginning of each call; changing it affects subsequent calls.

## Example output

Illustrative output for a successful request with synthetic data:

```text
==================== Request Details ====================
# Endpoint (POST) : https://example.com/api/products
# Request         : {"name":"Demo product"}
# Response Code   : 200
# Duration        : 125ms
# Response        : {"id":1,"status":"success"}
```

Filter Logcat by `OkHttpLoggerInterceptor`. Header fields appear before the endpoint when available and enabled. Query information may also appear separately. The current implementation logs status 200 at debug priority and other statuses at error priority, including successful 201 and 204 responses.

The detailed block is emitted after the downstream interceptor chain returns or throws. Duration measures that chain, not necessarily complete response download or JSON parsing.

## Retrofit integration

Add `implementation("com.squareup.retrofit2:retrofit:2.9.0")` (or its Groovy equivalent). Reuse the configured client.

```kotlin
val retrofit = retrofit2.Retrofit.Builder()
    .baseUrl("https://example.com/")
    .client(client)
    .build()
```

```java
retrofit2.Retrofit retrofit = new retrofit2.Retrofit.Builder()
        .baseUrl("https://example.com/")
        .client(client)
        .build();
```

A simple service can return a raw response body without a converter:

```kotlin
interface ProductApi {
    @retrofit2.http.GET("api/products")
    fun getProducts(): retrofit2.Call<okhttp3.ResponseBody>
}
val api = retrofit.create(ProductApi::class.java)
```

Add your preferred converter separately for typed DTOs. Close raw response bodies after use. Avoid adding another HTTP body logging interceptor to the same client unless duplicate logging is intentional.

## Legacy ServiceHandler integration

Existing Java applications can keep their public networking methods while replacing manual request/response logging with this interceptor. For example, inside a ServiceHandler using the shared configured client:

```java
private String execute(Request request) throws IOException {
    if (BuildConfig.DEBUG) {
        Timber.tag("OkHttpServiceHandler").i(
                "-> # Endpoint (%s) : %s",
                request.method(),
                request.url().newBuilder().username("").password("")
                        .query(null).fragment(null).build());
    }
    try (Response response = client.newCall(request).execute()) {
        return response.body() != null ? response.body().string() : null;
    }
}
```

Imports: `okhttp3.Request`, `okhttp3.Response`, `java.io.IOException`, `timber.log.Timber`. This helper logs immediately before execution, while the interceptor produces the detailed block later. It omits query parameters and URL credentials from the start log; sensitive path segments still require care.

Keep GET query parameters, form bodies and JSON bodies separate. In particular, preserve nested JSON objects and arrays by passing a JSONObject's serialized text directly into a JSON RequestBody rather than flattening it into string-valued form parameters.

## Interceptor ordering

Application interceptors run in registration order for requests and unwind in reverse order for responses. A possible configuration is:

```text
Request  -> Header interceptor -> Logger -> Decryption -> Server
Response <- Header interceptor <- Logger <- Decryption <- Server
```

Here the logger may observe a decrypted response. If the logger is registered after the decryption interceptor, it sees the downstream response before the outer decryption step. Choose deliberately based on your data handling requirements. Prefer logging non-sensitive metadata rather than decrypted payloads. Never bypass hostname or certificate validation for logging.

## Security and limitations

- No built-in header, query or JSON-field redaction is currently exposed. Authorization headers, cookies, tokens, PINs and personal data may appear in logs.
- The response peek uses an unbounded size. Large or streaming responses (including SSE) can cause high memory usage or delayed completion. Do not enable logging for streaming, downloads or large payloads.
- Request bodies are written to a buffer for inspection without checking one-shot or duplex semantics. Avoid enabling logging for uploads or non-repeatable bodies.
- Chunking limits individual log message length, not total memory usage or payload size.
- Network exceptions are rethrown. The current formatter omits explicit stack traces for IOExceptions; do not rely on the log as a complete failure report.
- Logging can affect timing and resource usage. Response peeking does not itself consume the caller's body, but it can buffer the response.
- Keep `NONE` in production. Audit other application logs and Timber trees separately. Do not use trust-all TLS configuration.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No output | Timber tree, Logcat filter, debug configuration and logger level. |
| Dependency cannot be resolved | Confirm local publication or access to the repository hosting the artifact. |
| Missing Gson or Timber classes | Add explicit runtime dependencies. |
| Duplicate network output | Remove redundant manual body logs or other logging interceptors. |
| No response body in BASIC | Current level behavior; use HEADERS only with safe test data. |
| Requests stall or memory increases | Disable logging, especially for large or streaming bodies. |
| Successful 201 appears as an error log | Known current status-priority behavior. |

## Development and testing

Build with JDK 17 and the configured Android SDK:

```bash
./gradlew :okhttp-logger-interceptor:assembleDebug
./gradlew :okhttp-logger-interceptor:testDebugUnitTest
./gradlew :okhttp-logger-interceptor:lintDebug
```

The following is a proposed test strategy, not a claim of existing test coverage. Use JUnit, OkHttp MockWebServer (matching the OkHttp version), and a capturing Timber tree. For Android-dependent formatter code, use Robolectric or instrumentation tests, or extract a pure Kotlin formatter.

| Area | Proposed verification |
| --- | --- |
| Levels | NONE bypasses formatting; characterize current levels before changing semantics. |
| HTTP | GET, JSON POST, form POST, query encoding, 200/201/204/400/500. |
| Response integrity | Caller can still read the original response after logging. |
| Formatting | JSON, Khmer/Unicode, plain text, empty and malformed payloads. |
| Failures | Timeout, disconnect and exception propagation. |
| Concurrency | Independent requests and runtime level changes. |
| Safety | Redaction, bounded previews, binary and one-shot bodies, streaming exclusions after implementation. |

Use local mock servers and synthetic credentials; do not call production APIs from unit tests.

## Roadmap

Proposed future work (not implemented or scheduled):

1. Establish characterization tests and a repeatable CI build.
2. Align logging levels with clearly documented semantics; treat behavioral changes as compatibility changes.
3. Add header/query/body redaction and safe defaults.
4. Bound request and response previews; skip streaming, binary and non-repeatable bodies.
5. Improve status classification, exception diagnostics and optional request-start logging.
6. Separate formatting from log output and support configurable log sinks and tags.
7. Validate supported OkHttp versions, publish reproducible releases and add Java/Kotlin sample applications.

## Contributing

Open an [issue](https://github.com/Chivorns/OkHttpLoggerInterceptor/issues) for bugs or proposals. Include library and OkHttp versions, Android API level, expected behavior and a minimal reproduction with sanitized logs. Keep pull requests focused and include regression tests for behavior changes. Never commit credentials or signing files.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).

Maintained by [Chivorns](https://github.com/Chivorns).
