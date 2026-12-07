# dizauth

Open source, relationship-based authorization as a service.

> **Status: early design and development.** There is no release yet, and APIs will change.

## What we are building

- An authorization service written in Rust, with PostgreSQL as the only stateful dependency
- gRPC and REST APIs
- Revision tokens, so a check after a revoke can be made to see it
- Explanations for every decision
- Schema tests that must pass before a schema is activated
- A React console, plus Rust and TypeScript SDKs

## What does Diz mean?

**Diz** is inspired by the ancient Persian concept of *Dezh* — a fortress or stronghold.

Historically, a Dezh represented strength, protection, resilience, and a place built to withstand challenges.

We embrace this idea as a symbol of building strong foundations, creating reliable systems, and developing technology that stands the test of time.

## Start here

- [dizauth](https://github.com/dizauth/dizauth): the engine
- [docs](https://github.com/dizauth/docs): design and documentation
- [Contributing](https://github.com/dizauth/.github/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/dizauth/.github/blob/main/SECURITY.md): report vulnerabilities privately
