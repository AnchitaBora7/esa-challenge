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
- [ ] Set up a Python environment and run one small test.
- [ ] Create a minimal Unity project and open a sample scene.
- [ ] Create a minimal React project and start its development server.
- [ ] Define simulation time, units, coordinate frames, and a synthetic telemetry schema.
- [ ] Document the exact setup steps after they work on this machine.

Phase 0 is complete when a clean checkout can run the Python test and web development server and open the Unity sample scene. The exact commands will be added as each part is set up and verified.

## Development approach

Work through the roadmap one phase at a time. Try each task independently, use official documentation, then ask for hints or a code review when stuck. Record test results and limitations rather than claiming unmeasured performance.

## Roadmap

The project follows the separately supplied `ESA_Unity_Capstone_Roadmap.md`. Its phases cover scientific simulation, Unity visualization, spacecraft subsystems, ESA anomaly benchmarks, backend services, the web console, reliability, security, and a final demo. Features beyond the first working version are plans, not completed functionality.
