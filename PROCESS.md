# Development process

I used OpenSpec to break the brief into small changes covering the scaffold, mock API, persistence, synchronization, authentication, worker screens, document capture and integration. Each change had its own branch, acceptance criteria and tests. The [change index](specs/tasks.md) links the implementation records.

## Working with AI

I used AI coding assistance to work through the scoped changes, investigate failures and draft tests and documentation. I reviewed the changes, tried the flows and asked for corrections where the behaviour or design did not match the brief. The [AI workflow recording](https://github.com/Xheghun/Temporada/releases/download/project-recordings-2026-11-08/Temporada-AI-Workflow.mp4) shows the workflow.

The architecture keeps screens separate from services, repositories and native adapters. That made it possible to test the offline rules without mounting the UI, and to check the actual SQLite, file and HTTP behaviour separately. Only fictional worker records were used.

## Verification

GitHub Actions checks branch and commit conventions, TypeScript, lint, formatting, architecture boundaries, tests, Expo configuration and an Android JavaScript export. The regression suite passes 212 tests: 97 component/domain tests, 5 architecture checks, 16 mock API tests, 86 persistence/integration tests and 8 E2E harness tests. Native Maestro journeys run separately from this total.

Maestro automates all eight brief scenarios against a bundled test app, real native storage and an isolated mock server. Two full suites passed on each Android target, API 34 and API 28 with 2 GB RAM, alongside supplemental restart/replay checks and bilingual small-screen layouts. iOS smoke passed sign-in, language persistence and worker switching. The [verification record](specs/traceability.md#current-automated-device-verification) links the executed runs and records one Android driver timeout whose fresh rerun passed; the [testing guide](testing/e2e/README.md) explains how to reproduce them. I also completed manual end-to-end UI testing on iOS and Android, including TalkBack and a lower-end Android emulator. [Question 3](docs/architecture-answers.md#3-store-review-and-low-end-devices) records the test coverage and measured Android 9 / 2 GB baseline.

The original assessment implementation and verification stopped at **299.91 minutes**. The [coding ledger](docs/coding-ledger.md) separates that work from the later redesign, fixes, documentation and recordings. The current application includes the later work.

## Pull requests and release scope

Changes go through ticketed branches and pull requests. Descriptions explain the behaviour changed, checks performed and any relevant limitations. CI results and review are separate: a passing check is evidence about that check, not approval of a release.

This submission uses a local mock backend. Production integration would need an agreed backend contract, HTTPS endpoints, feature-flag configuration, signing and privacy review. Internal builds, staging and production rollout are described in the [release plan](docs/release-plan.md); they are future deployment work, not completed assessment features. No store release or OTA deployment has been performed.

Both submission recordings are linked in the [README](README.md#projects-recordings). Recording details and the distinction between the original implementation and later demonstrations are in [docs/recordings.md](docs/recordings.md).
