# Inbound providers

Provider definitions for `inbound-connect`, the Inbound credential broker.
Each file in `providers/` describes one API: its hosts, base URL,
authentication style and, for OAuth, its endpoints and scopes. No file holds
a credential.

## Files

- `providers/<name>.toml`: one provider definition.
- `index.json`: the registry index `inbound-connect` reads. One entry per
  provider, with the sha256 of the file's exact bytes, its auth type, its
  hosts and its tier.
- `live-checks.json`: the live checks recorded so far.

## Tiers

- **Community** (`verification = "unverified"`): every provider starts here
  and stays here until a live check is recorded. Its endpoints, auth style
  and scopes have not been checked by a person against the live service.
  Read the file before you use it.
- **Verified**: `live-checks.json` holds a passing live connection check of
  this exact file (its sha256) by a named reviewer, at most 90 days old.
  A changed file, a later failed check or an expired check returns the
  provider to community.

## Use

```sh
inbound-connect provider search <query>
inbound-connect provider install <name>
inbound-connect provider report <name>
```

`provider install` downloads `index.json` and the one provider file from this
repository, checks the file's sha256 against the index, validates it and only
then installs it.

## Report a problem

Run `inbound-connect provider report <name>`. It opens a prefilled issue in
this repository with the label `provider-report` (recognisable credentials
are removed from the error text; read the issue before you submit it). You
can also open an issue yourself with that label.

## Licence

MIT. See [LICENSE](LICENSE).
