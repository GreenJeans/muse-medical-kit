# Muse Medical Kit — the `medical` field library

A field library for the Muse Setup Kit family: clinician field
modules that install alongside the core library
(`GreenJeans/muse-setup-kit`) and are verified with core's checker.
This repository holds module records and code only. The validated
content pack a learner studies from never enters this repository —
the one case shipped here is a synthetic FIXTURE, and the loader
refuses to run it as a pack.

## Modules

- **medical/derm-rehearsal** — dermatology diagnostic rehearsal:
  synthetic patients, a validated key, code-computed scores.
  **Educational rehearsal only. Synthetic patients only. Not
  medical advice. Not clinical decision support, and not a medical
  device. Never use it for a real patient.**
- **medical/derm-research** — a weekly literature digest over a
  learner-owned source list (PubMed E-utilities), deterministically
  ranked; the model never reorders the ranking.

Network, copied from the module records (the records govern):
derm-rehearsal is import time only — `tools/fetch_images.py` fetches
each pack image over https from its source_url (or a `--mirror` the
learner names) and verifies its sha256 before the pack is accepted;
sessions are offline, and the patient and grader roles run on the
agent's own model. Fetches are capped at 64 MiB per image and ignore
proxy environment variables (use --mirror behind a proxy).

## Provenance and verification

Both modules moved here on 2026-12-08 from
`GreenJeans/muse-setup-kit` at
`5a67802412ebc8c10903a6450d989f7d2c33c102` (the spin-out CORE_PIN);
their `rehearsed_at` evidence and `GATES.md` history are carried
verbatim, with pre-spin-out hashes given in full and qualified to
that repository.

This repo has no wizard manifest and vendors no tools. Verify it
with the core repository's checker at the CORE_PIN above:

```
python3 <muse-setup-kit>/tools/kit_selfcheck.py --field medical --repo <this checkout>
python3 <muse-setup-kit>/tools/build_directory.py --library medical --repo <this checkout>
```

The catalog is `directory.json` in this repository; its
`generated_from` is the pin an installer records.
