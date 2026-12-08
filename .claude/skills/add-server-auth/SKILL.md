---
name: add-server-auth
description: Add embedded auth server to a pico-boot app. Provides JWT issuance, wallet challenge/verify login, and JWKS endpoint via pico-server-auth.
argument-hint: [embedded|standalone]
allowed-tools: Read Grep Glob Write Edit
---

# Add Auth Server

Add pico-server-auth to the project: $ARGUMENTS

## What pico-server-auth provides

- `POST /api/v1/auth/challenge` — wallet login step 1 (`{"address"}`, returns a nonce)
- `POST /api/v1/auth/sign-in` — wallet login step 2 (`address`, `public_key`, `signature`, `challenge`, `algorithm`; issues the tokens)
- `POST /api/v1/auth/login` — password login (admin bootstrap)
- `GET /api/v1/auth/jwks` — JWKS for pico-client-auth token validation

Tokens are post-quantum (`ML-DSA-87`) by default. Wallets sign with ML-DSA-65/87; `Ed25519` and `secp256k1` are classical and must be listed explicitly. A wallet's `address` is the SHA-256 hex of its public key; `public_key` and `signature` travel as hex.

## Steps

1. **Add dependency** to `pyproject.toml`:
   ```toml
   "pico-server-auth>=0.3.0",
   ```

2. **Add config** to `application.yaml`:
   ```yaml
   server_auth:
     issuer: "http://localhost:8000"
     audience: "my-app"
     algorithm: "ML-DSA-87"
     key_dir: "./keys"  # persists signing.pem; empty = new key on every start
     auto_create_admin: true
     admin_email: "admin@example.com"
     admin_password: "changeme"
     challenge_ttl_seconds: 60
     supported_wallet_algorithms:
       - "ML-DSA-87"
       - "ML-DSA-65"
   ```

3. **For embedded mode** (auth in same process as your app):
   - pico-server-auth is auto-discovered by pico-boot — no code changes needed
   - Ensure `auth_client.issuer` and `auth_client.audience` match `server_auth`
   - Set `auth_client.accepted_algorithms: ["ML-DSA-87"]` to refuse classical tokens
   - Both share the same FastAPI app

4. **For standalone mode** (separate auth service):
   - Create a minimal `main.py`:
     ```python
     from pico_boot import init
     from pico_ioc import configuration, YamlTreeSource
     from fastapi import FastAPI

     container = init(
         modules=[],  # pico_server_auth is auto-discovered by pico-boot
         config=configuration(YamlTreeSource("application.yaml")),
     )
     app = container.get(FastAPI)
     ```
   - Other services point `auth_client.issuer` to this service's URL

## Custom ChallengeStore

The default in-memory store works for single-process. For multi-instance, register a custom `@component` implementing `ChallengeStore`:

```python
from pico_ioc import component
from pico_server_auth import ChallengeStore

@component
class RedisChallengeStore:
    def create(self, address: str) -> str: ...
    def validate(self, address: str, nonce: str) -> bool: ...
    def cleanup(self) -> int: ...
```

## Checklist

- [ ] Dependency added to pyproject.toml
- [ ] Config section `server_auth` in application.yaml
- [ ] `auth_client.issuer` matches `server_auth.issuer` (if using pico-client-auth)
- [ ] Wallet algorithms configured for your use case
- [ ] Admin credentials changed from defaults
