---
name: telegram-gateway-java-otp
description: Use this skill when integrating Telegram Gateway API OTP/phone verification into Java or Spring Boot projects using the Maven Central io.github.javoxirjava Telegram Gateway Java SDK. This skill helps add dependencies, configure TELEGRAM_GATEWAY_TOKEN, create send-code and verify-code flows, write Spring Boot controllers/services/DTOs when appropriate, and provide plain Java usage examples. This is for Telegram Gateway API, not Telegram Bot API.
---

# Telegram Gateway Java OTP Skill

## Purpose

Use this skill to help Java and Spring Boot developers integrate **Telegram Gateway API** phone verification / OTP flows using the published Maven Central Java SDK:

- `io.github.javoxirjava:telegram-gateway-core:1.0.0`
- `io.github.javoxirjava:telegram-gateway-spring-boot-starter:1.0.0`

This skill is focused on practical OTP verification tasks such as sending a verification message, checking verification status, wiring Spring Boot endpoints, configuring environment variables, and writing clear usage documentation.

## Critical distinction

Always clearly state:

> This is Telegram Gateway API, not Telegram Bot API.

Do not use Telegram Bot API libraries such as `telegrambots`, `telegraf`, BotFather bot tokens, polling, webhook bot updates, or bot commands for this skill.

## Default behavior

By default, assume the user wants a **Spring Boot 3.x integration**.

Use the plain Java/Maven example only when the user explicitly asks for:

- plain Java usage
- non-Spring usage
- minimal SDK example
- Java HttpClient based core client usage

## Supported tasks

This skill should help with:

- Adding Maven Central dependencies
- Adding Maven and Gradle dependency examples
- Configuring `TELEGRAM_GATEWAY_TOKEN`
- Configuring `application.yml`
- Creating `POST /auth/send-code`
- Creating `POST /auth/verify-code`
- Creating service-layer OTP verification logic
- Creating DTOs when the project is new or the user asks for generated classes
- Integrating into an existing Spring Boot project without forcing a new structure
- Adding exception handling
- Explaining E.164 phone number format, for example `+998901234567`
- Writing README and usage examples
- Providing plain Java usage examples when explicitly requested

## Not supported by default

Do not add these unless the user explicitly asks:

- Callback signature verification
- Tests
- Database-heavy authentication system
- JWT login system
- Frontend
- Telegram Bot API
- JitPack dependency
- Docker/Kubernetes deployment
- SMS provider fallback
- Redis/session cache

## Hard rules

1. Always use Maven Central dependency version `1.0.0`.
2. Never use old JitPack dependency.
3. Always mention that `TELEGRAM_GATEWAY_TOKEN` should be used as an environment variable.
4. Always validate or document that phone numbers must be in E.164 format.
5. Default endpoints are:

   ```http
   POST /auth/send-code
   POST /auth/verify-code
   ```

6. Do not generate duplicate controller/service/dto classes if the user already has a project structure.
7. If the existing project style is visible, adapt to it.
8. If the project is new or empty, generate a clean minimal structure.
9. Do not add callback signature verification unless requested.
10. Do not write tests unless requested.

## Dependency rules

### Spring Boot starter Maven dependency

Use this dependency for Spring Boot 3.x projects:

```xml
<dependency>
    <groupId>io.github.javoxirjava</groupId>
    <artifactId>telegram-gateway-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Spring Boot starter Gradle dependency

```gradle
dependencies {
    implementation 'io.github.javoxirjava:telegram-gateway-spring-boot-starter:1.0.0'
}
```

### Core Maven dependency

Use this only for plain Java or manual integration:

```xml
<dependency>
    <groupId>io.github.javoxirjava</groupId>
    <artifactId>telegram-gateway-core</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Core Gradle dependency

```gradle
dependencies {
    implementation 'io.github.javoxirjava:telegram-gateway-core:1.0.0'
}
```

## Configuration rules

For Spring Boot, prefer environment variable based configuration.

Example `application.yml`:

```yaml
telegram:
  gateway:
    token: ${TELEGRAM_GATEWAY_TOKEN}
```

Never hardcode the Telegram Gateway token in source code, examples, docs, tests, or README files.

## Recommended Spring Boot package structure

When creating from scratch, use a structure similar to:

```txt
src/main/java/com/example/auth/
  controller/
    TelegramOtpController.java
  service/
    TelegramOtpService.java
  dto/
    SendOtpRequest.java
    VerifyOtpRequest.java
    OtpVerificationResponse.java
  exception/
    TelegramGatewayExceptionHandler.java
```

If the project already has packages such as `auth`, `user`, `security`, `verification`, or `otp`, follow the existing structure instead of creating unrelated packages.

## Spring Boot endpoint contract

### Send code

```http
POST /auth/send-code
Content-Type: application/json

{
  "phoneNumber": "+998901234567"
}
```

Expected behavior:

- Validate phone number is present
- Validate phone number looks like E.164 format
- Call Telegram Gateway send verification method
- Return a response containing the request/message identifier needed for status checking
- Do not expose the gateway token

### Verify code / check status

```http
POST /auth/verify-code
Content-Type: application/json

{
  "requestId": "gateway-request-id",
  "code": "12345"
}
```

Expected behavior:

- Validate request id is present
- Validate code is present
- Call Telegram Gateway verification status/check method according to SDK API
- Return whether verification succeeded, failed, expired, or is still pending
- Do not create a full authentication system unless asked

## DTO generation rules

Generate DTOs only when useful. Good default DTOs:

```java
public record SendOtpRequest(String phoneNumber) {}
```

```java
public record VerifyOtpRequest(String requestId, String code) {}
```

```java
public record OtpVerificationResponse(
        boolean success,
        String status,
        String message
) {}
```

Adapt fields to the exact SDK response classes available in the user's project.

## Service generation rules

The service should:

- Keep controller thin
- Validate input
- Call the Telegram Gateway SDK client/service
- Convert SDK response to application response DTO
- Throw clear application exceptions
- Avoid leaking low-level SDK exceptions directly to API users

Use names such as:

- `TelegramOtpService`
- `TelegramGatewayOtpService`
- `PhoneVerificationService`

Pick the name that best matches the existing project.

## Exception handling rules

When adding Spring Boot exception handling, prefer a simple `@RestControllerAdvice`.

Handle:

- invalid phone number
- missing request id
- missing verification code
- Telegram Gateway SDK errors
- unexpected gateway response

Do not over-engineer the error model unless the project already has a standard error response.

## Plain Java usage rules

Plain Java is secondary. Use it only when requested.

When the user asks for plain Java usage:

- Use `telegram-gateway-core`
- Show Maven and/or Gradle dependency
- Show how to read `TELEGRAM_GATEWAY_TOKEN` from environment variables
- Show minimal send/check example
- Do not add Spring Boot annotations

## Callback signature verification

Do not add callback signature verification by default.

If the user explicitly asks for callback or webhook verification:

- Add a separate section/class for signature verification
- Clearly explain what is being verified
- Do not mix it into the basic send-code / verify-code flow unless needed
- Keep token/secret handling safe

## Test rules

Do not generate tests by default.

If the user asks for tests, generate only the requested level:

- unit test
- controller test
- service mock test
- integration test

Use mocks for Telegram Gateway calls unless the user explicitly asks for real API tests.

## Workflow for using this skill

When activated, follow this workflow:

1. Identify whether the user has an existing project or wants a new project.
2. Identify whether the target is Spring Boot 3.x or plain Java.
3. For Spring Boot, add the starter dependency.
4. For plain Java, add the core dependency.
5. Configure `TELEGRAM_GATEWAY_TOKEN`.
6. Add `application.yml` only for Spring Boot.
7. Add send-code and verify-code flow.
8. Create controller/service/dto only if needed.
9. Add exception handling if useful.
10. Add README usage instructions if requested or if creating a project from scratch.
11. Remind that this is Telegram Gateway API, not Telegram Bot API.
12. Remind that phone numbers must be E.164 format.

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

```txt
Use $telegram-gateway-java-otp. Integrate Telegram Gateway OTP into my existing Spring Boot auth module. Do not create duplicate DTOs or controllers; adapt to the existing project style.
```

## Final response checklist

Before finishing any answer using this skill, verify:

- Maven Central dependency is used
- Version is `1.0.0`
- No JitPack dependency is present
- `TELEGRAM_GATEWAY_TOKEN` is mentioned
- E.164 format is mentioned
- Telegram Gateway API is not confused with Telegram Bot API
- Callback verification is not added unless requested
- Tests are not added unless requested
