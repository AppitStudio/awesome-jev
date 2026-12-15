# typesafe-sdk-kotlin by Bontal (Kotlin Multiplatform and Java client for System One on Maven Central)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Independent Kotlin Multiplatform client for TypeSafe's System One API (`POST /v1/systemone`, `GET /v1/models`) with Android and JVM targets, callable from Kotlin or Java. Published to Maven Central as `net.bontal:typesafe-sdk-kotlin`; the maintainer says it is used in colivioo.com.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/pewriebontal/typesafe-sdk-kotlin) |
| Maintainer | [pewriebontal](https://github.com/pewriebontal) (Bontal LLC). Independently curated. |
| Format | Kotlin Multiplatform library (Maven Central, 0.1.0) |
| Requirements | Java 11+ or Android API 21+; Kotlin 2.2+ from Kotlin; a Ktor 3.3.3+ client engine you choose. `TYPESAFE_API_KEY` for live calls. |
| License | [MIT](https://github.com/pewriebontal/typesafe-sdk-kotlin/blob/bfaef52d6b10e7deb25dc3447830f4fa5d5ac9d4/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/commonMain/kotlin/net/bontal/typesafesdk/TypeSafeClient.kt`](https://github.com/pewriebontal/typesafe-sdk-kotlin/blob/bfaef52d6b10e7deb25dc3447830f4fa5d5ac9d4/src/commonMain/kotlin/net/bontal/typesafesdk/TypeSafeClient.kt) at the pinned commit. |

## When to use

- Android or JVM apps (Kotlin or Java) that want a typed System One client.
- Mismatch: several other Kotlin clients are listed (KLibJev, kojev, jev4k); compare API style before adopting.

## How it works

`TypeSafeClient` wraps the two documented endpoints over `ktor-client-core`, with typed question and answer classes, request options, retry strategy and logging hooks; the HTTP engine is left to the app. Integration evidence: [`src/commonMain/kotlin/net/bontal/typesafesdk/TypeSafeClient.kt`](https://github.com/pewriebontal/typesafe-sdk-kotlin/blob/bfaef52d6b10e7deb25dc3447830f4fa5d5ac9d4/src/commonMain/kotlin/net/bontal/typesafesdk/TypeSafeClient.kt).

## Get started

Add the artifact and a Ktor engine to Gradle (Maven projects use the `-jvm` artifact).

```sh
// build.gradle.kts
implementation("net.bontal:typesafe-sdk-kotlin:0.1.0")
implementation("io.ktor:ktor-client-okhttp:3.3.3")
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Support-triage example: [github.com/pewriebontal/typesafe-sdk-kotlin/blob/bfaef52d6b10e7deb25dc3447830f4fa5d5ac9d4/examples/src/main/kotlin/net/bontal/typesafesdk/examples/SupportTriage.kt](https://github.com/pewriebontal/typesafe-sdk-kotlin/blob/bfaef52d6b10e7deb25dc3447830f4fa5d5ac9d4/examples/src/main/kotlin/net/bontal/typesafesdk/examples/SupportTriage.kt)
- Maven Central: [central.sonatype.com/artifact/net.bontal/typesafe-sdk-kotlin](https://central.sonatype.com/artifact/net.bontal/typesafe-sdk-kotlin)
- Same maintainer: [typesafe-sdk-cpp](typesafe-sdk-cpp.md)

## Limits and data handling

Independent SDK by Bontal LLC, not an official TypeSafe product. Version 0.1.0. Every call sends your state to TypeSafe on your key.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit bfaef52d6b10](https://github.com/pewriebontal/typesafe-sdk-kotlin/tree/bfaef52d6b10e7deb25dc3447830f4fa5d5ac9d4). Inspected the README, LICENSE and the common-main sources on the `dev` default branch at the pinned commit; the library was not built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
