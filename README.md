# FIDI-SCIE HALE GCS Starter — 0.1

**Purpose:** UI/telemetry prototype for simulation and read-only monitoring architecture studies.
**Not flight software:** no real vehicle commands, actuator control, navigation upload, targeting, weapon integration, or safety certification.

## Run
Open `index.html` in a modern browser. It uses local synthetic data and requires no network.

## Contents
- `index.html`: operator dashboard shell
- `styles.css`: responsive dark aerospace UI
- `app.js`: synthetic telemetry ticker and event log
- `architecture.json`: proposed boundaries and interface contract

## Architecture guardrails
- Keep hardware adapters disabled until a specific documented device and authorized integration test plan exist.
- Validate data framing, units, timestamps, sequence numbers, stale-data behavior, and link-loss handling.
- Never treat browser UI as a flight-critical controller.
- Real aircraft integration requires qualified avionics engineers, vendor documentation, independent safety analysis, verification, and applicable aviation approvals.

## Suggested next development increment
1. Extract UI into Web Components.
2. Add typed telemetry schema and replay file support.
3. Add simulator adapter in a separate process with localhost-only configuration.
4. Add automated unit/integration tests and SIL test vectors.
5. Conduct HIL only in a controlled bench setup with hardware safety inhibit.
