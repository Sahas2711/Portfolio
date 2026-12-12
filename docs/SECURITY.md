# Security

## Scope

The site is static. It has no server, no login,
and no database.

## Rules

- Never commit a secret. No token, key, or
  password.
- Keep local `.env` files out of Git. They are
  listed in `.gitignore`.
- Load third-party scripts only from a trusted
  source.
- Keep dependencies at zero when possible.

## If a secret leaks

1. Rotate the secret at the provider.
2. Remove it from the working tree.
3. Report it in the change summary.

Do not rewrite old history without a clear plan.
