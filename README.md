<div align="center">

# UQAB

### Persona-shaped traffic protection for Tor

A research prototype combining a Tor pluggable transport, fixed-size cover records,
and a browser shell to study how traffic shaping changes an observer's ability to
infer when someone is browsing.

[Quick start](#quick-start) · [How it works](#how-it-works) · [Evaluation](#evaluation) · [Documentation](#documentation)

</div>

---

## Why UQAB?

Tor encrypts traffic, but patterns in packet timing and volume can still reveal
when a user is active. UQAB explores one way to make those patterns less
informative: carry Tor streams through a persistent tunnel that sends fixed-size
records on a persona-driven timetable, including while the user is idle.

This repository brings the transport, persona pipeline, browser app, lab
simulation, and evaluation harness together. It is a **research prototype**, not
a production-ready anonymity guarantee. See [lab limitations](docs/LAB_MODE.md)
and the [verification notes](docs/VERIFICATION.md) before interpreting results.

## At a glance

| Area | What is here |
| --- | --- |
| Transport | SOCKS5 front end, multiplexed sessions, mutual TLS 1.3, fixed-size cover records |
| Personas | Hand-authored and local-LLM personas, validation, opt-in browsing-profile learner |
| Evaluation | A/B/C experiments, traffic features, observer classifiers, bootstrap confidence intervals |
| App | Electron browser shell with setup wizard, live status panel, and control API |
| Lab | Tor-free mock stack for repeatable demos and tests; clearly separated from real-Tor claims |

## How it works

```mermaid
flowchart LR
    Browser[Browser tabs] --> SOCKS[SOCKS5 client]
    SOCKS --> Mux[Multiplexed PT session]
    Mux --> Records[Fixed-size cover records]
    Persona[Persona timetable] --> Records
    Records --> TLS[Mutual TLS 1.3]
    TLS --> Bridge[PT server / bridge]
    Bridge --> Tor[Tor or lab mock]
    Tor --> Web[Destination]
```

One client uses one persistent shaped tunnel. Multiple browser streams share the
session, and cover records continue during idle periods. The `lab/` stack is
intended for local demonstration and software verification; it does **not**
reproduce Tor circuits or real-world network conditions.

## Evaluation snapshot

The committed sample report records a **lab-mode** comparison over 3 runs and 36
loads per configuration. In that dataset, the observer's ACTIVE/IDLE F1 was
0.973 for plain traffic and 0.487 for persona cover; persona cover used about
5.99× page-byte overhead. These are preliminary simulation results—not a claim
of protection on the live Tor network. The small sample and wide confidence
intervals matter; read the [full report and caveats](docs/report/sample-results.md)
before drawing conclusions.

## Quick start

Requires Python 3.11+. The engine uses the standard library; development and test
tools are installed as an optional extra.

```bash
python -m venv .venv
# Linux / macOS
. .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -e ".[dev]"
```

Run the Tor-free demonstration stack:

```bash
python -m lab.stack --persona high --socks-port 9150
```

Run the A/B/C evaluation and generate a report:

```bash
python -m experiments.compare --loads 30
python -m experiments.report
```

Run the automated checks:

```bash
python -m pytest -q
python -m ruff check .
python -m mypy .
```

For packaging, setup, Tor configuration, and the Electron shell, start with the
[User Guide](docs/USER_GUIDE.md) and [Packaging Guide](docs/PACKAGING.md).

## Repository map

```text
analysis/      Traffic features and observer classifiers
app/           Electron browser shell
app_api/       Local control API and engine supervisor
cover/         Record framing and persona timetable scheduler
experiments/   Experiment orchestration, comparison, and report generation
lab/           Tor-free mock components for demos and tests
persona/       Persona schemas, validation, and generation
profile/       Opt-in capture and privacy-aware profile learning
pt/            SOCKS5 client, transport sessions, and multiplexing
protocol/      Wire framing
security/      Fail-closed transport guard
storage/       Experiment database
tunnel/        Mutual-TLS helpers
```

## Documentation

- [User Guide](docs/USER_GUIDE.md) — installation, setup, use, and troubleshooting
- [Lab Mode](docs/LAB_MODE.md) — what the simulation does and does not establish
- [Verification](docs/VERIFICATION.md) — automated checks and environment limitations
- [Sample Results](docs/report/sample-results.md) — generated comparison and caveats
- [Design Decisions](docs/DESIGN_DECISIONS.md) — architecture decisions and rationale
- [Packaging](docs/PACKAGING.md) — installers and portable bundles
- [Report Guide](docs/REPORT.md) — experiment report structure

## Responsible use

This project is for authorized research, education, and privacy engineering.
Use wireless-security and offensive-security components only in systems and
networks where you have explicit permission. UQAB is experimental software; it
has not been independently audited and must not be treated as a guarantee of
anonymity or security.

## License

UQAB project code is provided under the terms in [`LICENSE`](LICENSE). The
browser shell is derived from [Min](https://github.com/minbrowser/min) and retains
its upstream Apache-2.0 license and notice under `app/`.
