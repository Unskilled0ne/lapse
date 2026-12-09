> **Moved.** This guard is now `lapse` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# lapse

**JWT expiry enforced — an expired token proven rejected both ways in CI.**

A JWT's whole value as a session/access token is that it stops working after its
`exp` time. Decoding with `options={"verify_exp": False}` — sometimes added to
silence a clock-skew error in development and then left in — means a leaked or
stolen token is valid **forever**. `lapse` shows an expired token being accepted
with the check off, then shows enforcement rejecting it against the real PyJWT
engine — on every push.

```
verify_unsafe(long-expired token)        ─► {"sub":"alice"}  accepted          → FOREVER-VALID (the risk)
verify_safe(  long-expired token)         ─► ExpiredSignatureError               → REJECTED
verify_safe(  token with no exp claim)    ─► MissingRequiredClaimError           → REJECTED (can't be immortal)
verify_safe(  currently-valid token)      ─► {"sub":"alice"}                     → OK
verify_safe(  just-expired, leeway=30)    ─► accepted (clock-skew tolerance)      → OK
```

## How it works

[`lapse.py`](lapse.py):

- **`verify_safe(token, key, leeway)`** — `jwt.decode` with
  `options={"require": ["exp"], "verify_exp": True}`. PyJWT raises
  `ExpiredSignatureError` for an expired token and `MissingRequiredClaimError`
  if `exp` is absent, so a token can neither outlive its expiry nor dodge the
  check by omitting the claim. `leeway` allows a few seconds of clock skew.
- **`verify_unsafe`** — decodes with `verify_exp` off, included only to
  demonstrate accepting an expired token.

## Run it

Requires Docker. The suite installs the pinned `PyJWT` and runs against the real
engine; no host ports are published.

```bash
bash tests/run_exp.sh
```

Expected tail:

```
 lapse jwt expiry: 6 passed, 0 failed
```

## Layout

```
lapse.py            verify_safe (enforce + require exp) + verify_unsafe (the demo)
requirements.txt    PyJWT pinned
tests/test_lapse.py the two-way proof (expired accepted with check off, then rejected; missing-exp refused; leeway)
tests/run_exp.sh    runs it in a pinned Python image against real PyJWT
.github/workflows/  CI: the expiry proof + shellcheck
```

## Limits (what this does and does not prove)

- **Short expiry + refresh beats one long-lived token.** Enforcing `exp` is
  necessary but keep access tokens short-lived and use a separate, revocable
  refresh token; a stolen token is then useful only briefly.
- **`exp` is not revocation.** A valid, unexpired token can't be un-issued by
  expiry alone. For logout/compromise, keep a short deny-list (jti) or rotate the
  signing key; pair with the companion `rekey` session-rotation repo.
- **Fix clock skew with `leeway`, not by disabling the check.** A few seconds of
  `leeway` handles drift; turning verification off to avoid a skew error is how
  this vulnerability gets introduced.
- **This complements signature checks.** Also pin algorithms and keep the secret
  strong (companion `pinion` and `keystone` repos) — a verified-but-expired token
  must still be refused, which is what this proves.
- **`verify_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
