# Spring Boot application.yml

Use environment variable based configuration.

```yaml
telegram:
  gateway:
    token: ${TELEGRAM_GATEWAY_TOKEN}
```

Run example:

```bash
export TELEGRAM_GATEWAY_TOKEN=your_token_here
```

Windows PowerShell example:

```powershell
$env:TELEGRAM_GATEWAY_TOKEN="your_token_here"
```

Rules:

- Do not hardcode the token.
- Do not commit real tokens.
- Use E.164 phone numbers, for example `+998901234567`.
