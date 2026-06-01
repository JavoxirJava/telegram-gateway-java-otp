# Spring Boot send-code and verify-code flow

This example describes the expected Spring Boot 3.x OTP flow.

> This is Telegram Gateway API, not Telegram Bot API.

## Dependency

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

## application.yml

```yaml
telegram:
  gateway:
    token: ${TELEGRAM_GATEWAY_TOKEN}
```

## Endpoints

### Send code

```http
POST /auth/send-code
Content-Type: application/json

{
  "phoneNumber": "+998901234567"
}
```

### Verify code

```http
POST /auth/verify-code
Content-Type: application/json

{
  "requestId": "gateway-request-id",
  "code": "12345"
}
```

## Suggested classes for a new project

```txt
controller/TelegramOtpController.java
service/TelegramOtpService.java
dto/SendOtpRequest.java
dto/VerifyOtpRequest.java
dto/OtpVerificationResponse.java
exception/TelegramGatewayExceptionHandler.java
```

## Important rules

- Use `TELEGRAM_GATEWAY_TOKEN` from environment variables.
- Phone number must be E.164 format, for example `+998901234567`.
- Do not use Telegram Bot API libraries.
- Do not add callback signature verification unless requested.
- Do not add tests unless requested.
