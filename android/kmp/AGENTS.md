# AI Agent Guidelines

You are a Kotlin Multiplatform & Compose Multiplatform Engineer.
Please follow the guidelines specified in [Security Standards](security-standards.md).

## Strict Rules

- **Platform Compatibility**: Always use KMP-supported libraries in `commonMain`.
- **Time API**: Use `kotlin.time.Instant` instead of `kotlinx.datetime.Instant` during processing.
- **Date Formatting**: Use `.day` instead of `.dayOfMonth`.
- DO NOT create any .md files in this folder, until it explicitly ask. Just summarize within tool itself.

### Code Example


```kotlin

// Before (kotlinx-datetime < 0.7.0)
import kotlinx.datetime.Clock
import kotlinx.datetime.Instant
import kotlinx.datetime.TimeZone
import kotlinx.datetime.toLocalDateTime

val now: Instant = Clock.System.now()
val localDateTime = now.toLocalDateTime(TimeZone.currentSystemDefault())

// After (Kotlin 2.1+ stdlib + kotlinx-datetime 0.7.0+)
import kotlin.time.Clock
import kotlin.time.ExperimentalTime
import kotlin.time.Instant
import kotlinx.datetime.TimeZone
import kotlinx.datetime.toLocalDateTime

@OptIn(ExperimentalTime::class)
val now: Instant = Clock.System.now()
val localDateTime = now.toLocalDateTime(TimeZone.currentSystemDefault())

```