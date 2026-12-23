# digital_pipette_server: session guide

Read this first in every session, and update it when the status changes. Status as of 2026-12-22, from the repository itself.

## What this is

Raspberry Pi server that drives the syringe-based [Digital Pipette](https://doi.org/10.1039/D3DD00115F). Science Jubilee calls it through its [HTTPSyringe tool](https://github.com/machineagency/science-jubilee/blob/main/src/science_jubilee/tools/HTTPSyringe.py). Author: Brenden Pelkie.

## Objectives

Run several syringe tools on a Jubilee. Next steps are not written down in this repository. **Ask Lilo Pozzo or the maintainer before starting new work.**

## Status

- Last change 2025-05-02. Everything in branch `silica_jubilee` is already in `main`.

## Where things are

| File | Contents |
|---|---|
| `digital_pipette.py` | One syringe: volume to servo position |
| `serve_pipette.py` | HTTP server (Flask) for all syringes |
| `example_config.json` | Template: copy it for each syringe |

## Working here

Runs on a Raspberry Pi with [pigpio](https://abyz.me.uk/rpi/pigpio/). It cannot drive hardware from a normal computer. See `readme.md` for setup as a service.

## Known gaps

- Syringes are added by editing `serve_pipette.py`.
- No tests.

## Rules

- **Never move a real robot without a clear go-ahead for that run.** Test in simulation first. The person at the machine starts it, with a hand near the emergency stop.
- Never invent offsets, calibration values or concentrations. They are measured at the machine.
- Changes go through a branch and a pull request. The maintainer decides what is merged.
- Follow the group's [repository guide](https://github.com/pozzo-research-group/.github/blob/main/REPOSITORY_GUIDE.md). No passwords, raw data or large files.
- **Wrong servo limits can break the syringe or the motor.** Never guess `full_position`, `empty_position` or `us_per_uL`.
