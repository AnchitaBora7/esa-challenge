# Orbital Sentinel

Orbital Sentinel is a learning project for a virtual spacecraft simulator and mission control platform. The goal is to simulate a spacecraft, display its state and telemetry, and later investigate faults with anomaly detection. It is an independent capstone inspired by the ESA Spacecraft Anomaly Challenge; it is not an ESA mission simulator or flight software.

## Project goals

- Simulate one spacecraft in a simplified Earth orbit.
- Visualize its orbit and status in Unity.
- Record and display synthetic telemetry.
- Add reproducible faults and anomaly detection in later phases.
- Keep experiments on real ESA telemetry separate from synthetic simulation data.
- Run locally without paid services.

## Current status

**Phase 0: requirements and environment setup.** The simulator, Unity client, web console, and anomaly detector have not been implemented yet.

## First working version (P0)

The first milestone is one spacecraft with a simplified orbit and basic status values. A user should be able to start and pause a run, see the spacecraft's position, and inspect recent telemetry. Later milestones will add fault injection, ESA benchmark experiments, a web console, security, and distributed processing.

## Phase 0 checklist

- [ ] Write user stories and testable acceptance criteria for the first working version.
- [ ] Record the operating system, hardware, and development tool versions.
- [x] Set up a Python environment and run one small test.
- [ ] Create a minimal Unity project and open a sample scene.
- [ ] Create a minimal React project and start its development server.
- [x] Define simulation time, units, coordinate frames, and a synthetic telemetry schema.
- [ ] Document the exact setup steps after they work on this machine.

Phase 0 is complete when a clean checkout can run the Python test and web development server and open the Unity sample scene. Python has been tested locally; the web server and Unity steps below still need verification.

## Local setup (Windows PowerShell)

Run commands from the repository root unless a step says otherwise. Install Git, VS Code, `uv`, Node.js LTS, and Unity Hub separately. Keep `.venv/`, `web/node_modules/`, and Unity's generated `Library/` folder out of Git.

### Python

Use Python 3.13, as recorded in `.python-version`. On this machine, Windows Application Control blocks the Python download managed by `uv` and the separate `pytest` launcher, so use the existing Python installation and invoke pytest as a module:

```powershell
uv sync --no-managed-python
uv run --no-managed-python python -m pytest
```

The expected result for the current setup test is `1 passed`. `uv sync` recreates `.venv` from `pyproject.toml` and `uv.lock`; do not commit `.venv`.

### Web app

The React and TypeScript starter app is in `web/`. From the repository root:

```powershell
cd web
npm ci
npm run dev
```

Open the local address printed by Vite (usually `http://localhost:5173`). Stop the server with Ctrl+C. To run the configured checks from `web/`:

```powershell
npm run lint
npm run build
```

These web commands are documented from `web/package.json` and still need a clean-checkout verification.

### Unity (clean-checkout verification pending)

The Unity Universal 3D project is in `esa-unity/`. Install Unity 6.3 LTS through Unity Hub, then open the project from this folder. Use the existing Git repository rather than creating a second one in Hub.

After the Unity project is committed, a fresh checkout should be opened through Unity Hub with **Add project from disk**, selecting `esa-challenge/esa-unity/`. The Editor may need to import assets on first open; confirm the sample scene opens without errors.

## Simulation units and coordinates

The planned Python simulation uses SI units for all physics calculations:

| Quantity | Unit |
| --- | --- |
| Position and distance | metres (m) |
| Time and integration step | seconds (s) |
| Velocity | metres per second (m/s) |
| Acceleration | metres per second squared (m/s^2) |
| Mass | kilograms (kg) |
| Angle and angular velocity | radians (rad), radians per second (rad/s) |
| Energy and power | joules (J), watts (W) |
| Temperature | kelvin (K) |

Orbit position and velocity will be represented in an Earth-centred inertial (ECI) frame. Simulation time is elapsed seconds from a recorded UTC start epoch; it is separate from wall-clock time. Unity will convert and scale these values for rendering rather than use Earth-scale metre coordinates directly. Any displayed values in kilometres, degrees, or Celsius will be converted explicitly from the stored SI values.

## Simulation clock (planned)

- Each run records a UTC start epoch, an initial spacecraft state, a random seed, and a fixed step length. The initial step is 1 second (`1,000,000,000` ns); later experiments may choose another fixed step.
- At step index `n`, `sim_time_ns = n * step_ns` is elapsed simulation time. Physics advances by whole fixed steps, independently of wall-clock time.
- Pause leaves the step index and state unchanged; resume continues from them. A speed multiplier changes how quickly steps run for display, not the physics step size.
- Display UTC is the start epoch plus `sim_time_ns`. `ingest_time_utc` records when telemetry reaches storage and is not used to integrate the orbit.
- Replaying the same initial state, step length, seed, and ordered commands must reproduce the same states. Later checkpoints will preserve the step index, state, and random-generator state.

## Synthetic telemetry schema (planned)

Each record represents one scalar channel reading. Version 1 has these fields:

| Field | Type and meaning |
| --- | --- |
| `schema_version` | Integer contract version; starts at `1` |
| `event_id` | Stable unique string for deduplication, unchanged on replay |
| `run_id` | Simulation run identifier |
| `spacecraft_id` | Spacecraft identifier |
| `source` | `synthetic` for simulator output; ESA data remains a separate source |
| `sequence` | Increasing integer per run, spacecraft, and channel |
| `sim_time_ns` | Integer nanoseconds elapsed since the run's UTC start epoch |
| `ingest_time_utc` | ISO 8601 UTC timestamp when this record was received |
| `channel` | Named quantity, including coordinate frame where applicable |
| `value` | Number, or `null` when the reading is missing |
| `unit` | SI unit symbol, such as `m` or `m/s` |
| `quality` | `ok`, `missing`, or `invalid` |

Example synthetic reading:

```json
{
  "schema_version": 1,
  "event_id": "run-001/sat-001/eci_position_x/0",
  "run_id": "run-001",
  "spacecraft_id": "sat-001",
  "source": "synthetic",
  "sequence": 0,
  "sim_time_ns": 0,
  "ingest_time_utc": "2026-12-08T00:00:00Z",
  "channel": "eci_position_x",
  "value": 7000000.0,
  "unit": "m",
  "quality": "ok"
}
```

Missing readings keep `value: null` and `quality: missing`; they are not silently interpolated. Real ESA telemetry retains its own source label, timestamps, and feature pipeline.

## Development approach

Work through the roadmap one phase at a time. Try each task independently, use official documentation, then ask for hints or a code review when stuck. Record test results and limitations rather than claiming unmeasured performance.

## Roadmap

The project follows the separately supplied `ESA_Unity_Capstone_Roadmap.md`. Its phases cover scientific simulation, Unity visualization, spacecraft subsystems, ESA anomaly benchmarks, backend services, the web console, reliability, security, and a final demo. Features beyond the first working version are plans, not completed functionality.
