# telegram-gateway-java-otp

A Codex Skill for integrating **Telegram Gateway API OTP / phone verification** into Java and Spring Boot projects using the Maven Central Java SDK by `JavoxirJava`.

> This is Telegram Gateway API, not Telegram Bot API.

## What this skill does

This skill helps an agent add Telegram Gateway based OTP verification to a project.

Main focus:

- Spring Boot 3.x OTP integration
- `POST /auth/send-code`
- `POST /auth/verify-code`
- service layer
- DTOs when needed
- exception handling
- `application.yml` configuration
- Maven and Gradle dependency examples

Secondary support:

- plain Java/Maven or Gradle usage with `telegram-gateway-core`

## Dependencies

### Spring Boot starter

Maven:

```xml
<dependency>
    <groupId>io.github.javoxirjava</groupId>
    <artifactId>telegram-gateway-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

Gradle:

```gradle
dependencies {
    implementation 'io.github.javoxirjava:telegram-gateway-spring-boot-starter:1.0.0'
}
```

### Core Java client

Maven:

```xml
<dependency>
    <groupId>io.github.javoxirjava</groupId>
    <artifactId>telegram-gateway-core</artifactId>
    <version>1.0.0</version>
</dependency>
```

Gradle:

```gradle
dependencies {
    implementation 'io.github.javoxirjava:telegram-gateway-core:1.0.0'
}
```

## Required environment variable

```bash
TELEGRAM_GATEWAY_TOKEN=your_token_here
```

Do not hardcode the token in source code.

## Spring Boot configuration

```yaml
telegram:
  gateway:
    token: ${TELEGRAM_GATEWAY_TOKEN}
```

## Phone number format

Phone numbers must be in E.164 format.

Example:

```txt
+998901234567
```

## Install

```bash
npx skills add JavoxirJava/telegram-gateway-java-otp
```

## Prompt examples

```txt
Use $telegram-gateway-java-otp. Add Telegram Gateway API OTP verification to my Spring Boot 3 project using Maven Central dependency version 1.0.0. Create /auth/send-code and /auth/verify-code endpoints, service, DTOs, application.yml config, and exception handling. Use TELEGRAM_GATEWAY_TOKEN and E.164 phone numbers.
```

```txt
Use $telegram-gateway-java-otp. Generate a minimal Spring Boot 3 demo auth flow for Telegram Gateway OTP verification with Maven and Gradle dependency examples. This is Telegram Gateway API, not Telegram Bot API.
```

```txt
Use $telegram-gateway-java-otp. Show a plain Java Maven example using telegram-gateway-core:1.0.0 and TELEGRAM_GATEWAY_TOKEN to send a verification message and check verification status.
```

## Scope

Included by default:

- Spring Boot 3.x integration
- Maven Central dependency version `1.0.0`
- send-code and verify-code endpoints
- service and DTO creation when needed
- exception handling
- README/usage examples

Not included by default:

- callback signature verification
- tests
- frontend
- Telegram Bot API
- JitPack dependency
