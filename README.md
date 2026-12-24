# Purpose Source transparency log

A public copy of the Purpose Source transparency log. Each certificate and record Purpose Source issues or revokes enters the log as a hash, a type and a time, and nothing else: no names, no email addresses. This copy, archived by [Software Heritage](https://www.softwareheritage.org/), lets anyone check that the log only grows and that nothing in it was changed or taken back.

## What is in here

- `ct/`: the log, in numbered segments, byte for byte as served at `https://api.purposesource.org/ct/latest.json` and the numbered files beside it.
- `checkpoints/`: every signed checkpoint seen, each with the Software Heritage snapshot that holds it. The folder appears with the first checkpoint.
- `jwks.json`: the public keys the checkpoints are signed with.
- `tools/` and `tests/`: the verifier and its tests.

A workflow in this repository reads the log every hour and commits what is new. It also notes here when it asks Software Heritage for a copy. If the served log ever fails a check, it records the evidence under `incidents/` and opens an issue.

## Verify it yourself

You need git and Node.js 22 or later. There is nothing to install.

```sh
git clone https://github.com/purposesource/transparency-log
cd transparency-log
node tools/verify.mjs --env prod              # the files as they stand
node tools/verify.mjs --env prod --history    # every commit against the one before
node --test tests/*.test.mjs                  # the verifier's own tests
```

The verifier prints `every check holds` and exits 0, or names each failure and exits 1. What it checks, and how the mirror decides what to commit, is in [`HOW-IT-WORKS.md`](HOW-IT-WORKS.md).

The log is empty until the first certificate is issued. To look for one certificate, take the SHA-256 of its signed text and search for it in `ct/`: [step by step](https://purposesource.org/docs/verify#step-3--check-transparency-log-inclusion).

## Related

[purposesource.org](https://purposesource.org) · [The licence](https://purposesource.org/license) · [The registry](https://purposesource.org/registry) · [Keys and the transparency log](https://purposesource.org/trust/keys) · [Specification](https://github.com/purposesource/spec)

## Licence

The log files are public data. The tools are under the Apache License 2.0 ([`tools/LICENSE`](tools/LICENSE)).

---

Kept by the [Purpose Source Association](https://purposesource.org/about), Switzerland. If something here is wrong or unclear, please open an issue. For a security hole, write to security@purposesource.org instead.
