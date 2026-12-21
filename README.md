# Inbound providers

Provider definitions for `inbound-connect`, the Inbound credential broker.

Each file in `providers/` describes one API: its hosts, base URL, authentication style and, for OAuth, its endpoints and scopes. No file holds a credential.

## Files

| File | What it holds |
|---|---|
| `providers/<name>.toml` | One provider definition |
| `index.json` | The registry index `inbound-connect` reads. One entry per provider, with the sha256 of the file's exact bytes, its auth type, its hosts and its tier |
| `live-checks.json` | The live checks recorded so far |

## Tiers

- **Community** (`verification = "unverified"`): every provider starts here and stays here until a live check is recorded. Nobody has checked its endpoints, auth style or scopes against the live service. Read the file before you use it.
- **Verified**: `live-checks.json` holds a passing live connection check of this exact file (its sha256) by a named reviewer, at most 90 days old. A changed file, a later failed check or an expired check returns the provider to community.

## Use

```sh
inbound-connect provider search <query>
inbound-connect provider install <name>
inbound-connect provider report <name>
```

`provider install` downloads `index.json` and the one provider file from this repository. It checks the file's sha256 against the index, validates it, and only then installs it.

## Report a problem

1. Run `inbound-connect provider report <name>`.
2. It opens a prefilled issue in this repository with the label `provider-report`.
3. Read the issue before you submit it. Recognisable credentials are removed from the error text, but check it yourself.

You can also open an issue yourself with the `provider-report` label.

## Licence

MIT. See [LICENSE](LICENSE).
