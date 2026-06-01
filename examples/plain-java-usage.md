# Plain Java usage

Plain Java support is secondary. Use it only when the user explicitly asks for non-Spring usage.

> This is Telegram Gateway API, not Telegram Bot API.

## Maven dependency

```xml
<dependency>
    <groupId>io.github.javoxirjava</groupId>
    <artifactId>telegram-gateway-core</artifactId>
    <version>1.0.0</version>
</dependency>
```

## Gradle dependency

```gradle
dependencies {
    implementation 'io.github.javoxirjava:telegram-gateway-core:1.0.0'
}
```

## Token

Read token from environment variable:

```java
String token = System.getenv("TELEGRAM_GATEWAY_TOKEN");

if (token == null || token.isBlank()) {
    throw new IllegalStateException("TELEGRAM_GATEWAY_TOKEN is not configured");
}
```

## Phone number

Use E.164 format:

```txt
+998901234567
```

## Agent instruction

When writing the actual code, inspect the installed SDK API and use the exact class and method names available in `telegram-gateway-core:1.0.0`. Do not invent unavailable class names if the project already contains SDK source or dependency metadata.
