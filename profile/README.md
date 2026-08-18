# Notarium

Notarium is a private, local-first Android app for people managing chronic illness or disability alongside workplace leave and accommodation.

It logs symptoms, medications, and flares, and turns them into documentation you can hand to HR, an attorney, or the EEOC. Accommodation disputes are won and lost on records. Most of us are keeping those records in a notes app, or not at all, and discovering the gap at the worst possible moment.

## How your data is handled

Everything stays on your device by default. There is no account to create and no server that has to be trusted.

- The database is encrypted with SQLCipher. Its passphrase is wrapped by a hardware-backed key that will not unlock unless the device is unlocked.
- The most sensitive columns carry a second layer of AES-256-GCM on top, so they remain ciphertext even if the database layer is bypassed.
- Any sync is opt-in per category of data, never all-or-nothing, and payloads are sealed on the device before they reach a relay. The relay cannot read them.
- No analytics, no crash reporting, no advertising SDKs, no third-party telemetry of any kind.
- Android's cloud backup and device-to-device transfer are switched off, so health data cannot ride along into someone else's infrastructure.

Security claims are worth what you can verify. The source is public, builds are reproducible against published digests, and dependency verification is enforced at build time.

## Repositories

- **notarium**: the Android app, AGPL-3.0.
- **notarium-web**: the notarium.health site.
- **notarium-med-catalog**: medication reference data built from RxNorm, DailyMed, and openFDA.

## Contributing

Start with `CONTRIBUTING.md` in the app repo. Contributions come in under AGPL-3.0 with a DCO sign-off. There is no CLA and you keep your copyright.

The [Code of Conduct](https://notarium.health/code-of-conduct) applies in every project space. It carries additions written for this particular project. The short version: nobody has to disclose a diagnosis to justify a bug report, and health information shared in an issue stays in that issue.

## Status

Alpha, and pre-1.0. Only the most recent release receives security fixes. Report vulnerabilities to security@notarium.health, or see `SECURITY.md` for the disclosure policy and PGP key.

The project is currently an LLC and is converting to a nonprofit, so that the mission cannot later be sold. There is no venture funding, no corporate sponsor, and no paid tier. The app is free and stays free.
