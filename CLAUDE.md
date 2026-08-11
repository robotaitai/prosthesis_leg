# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Python control stack for a prosthetic **hip joint** driven by a **MAB Robotics MD** drive over a
**CANdle USB** CAN adapter (CAN ID 100, gear ratio 27:1). Runs on a Raspberry Pi or Linux PC and
depends on the vendor `pyCandle` SDK (installed via the `candlesdk` package). This controls real
motorized hardware attached to a body — safety gating (calibration, safe-range clamps, torque
trip limits) is a first-class concern in every script, not incidental.

## Safety rules

- Never run motor-output commands or use `--enable` unless the user explicitly asks to run hardware.
- Default to dry-run for motion scripts.
- Never modify calibration values, safe limits, torque limits, impedance gains, or other safety
  parameters without explicit approval.
- Never remove, weaken, or bypass safety checks without explicit approval.
- Before running hardware-control code, explain what command will run and what physical behavior
  it may cause.
- Prefer code inspection and editing without executing hardware-facing commands.

## Commands

```bash
make install        # venv + `pip install -e .` + add user to `dialout` group for USB access
make wizard          # launch the curses setup wizard (scripts/00_wizard.py) — main entry point
make calibrate       # run scripts/01_calibrate_limits.py directly
make sweep           # run scripts/04_gesture_sweep.py --enable
make sine            # run scripts/05_gesture_sine.py --enable
make update-deps     # pip install --upgrade -e .
make clean           # remove venv and __pycache__ dirs
```

No lint/test/build tooling is configured — there is no test suite, linter config, or CI in this
repo currently.

Manual (non-Make) setup: `python3 -m venv venv && source venv/bin/activate && pip install -e .`,
then `sudo usermod -aG dialout $USER` (requires logout/reboot to take effect).

All gesture/motion scripts (`04`, `05`, `06`) default to a **dry-run** (prints the commanded
trajectory, no CAN output) unless `--enable` is passed. Always test dry-run first when changing
motion logic. Every script accepts `--help`.

## Architecture

**Everything runs from the project root** — scripts load config via the relative path
`config/default.yaml` (`Path("config/default.yaml")`), not an absolute or installed-package path.

- `src/prosthesis_leg/mab_interface.py` — the *only* file that touches the vendor `pyCandle` SDK.
  `MabMd` wraps: connect, `init()` (sets max torque), `enable_impedance(kp, kd)`,
  `set_target_position()`, `read_state()` (pos/vel/torque via CAN registers), `disable()`. The MD
  drive has a watchdog that cuts output if not polled frequently — every control loop in every
  script calls `read_state()`/`set_target_position()` at 50–100 Hz partly just to keep this alive,
  not only for control purposes.

- `config/default.yaml` — single source of truth for drive ID, CAN datarate, gear ratio, loop
  rate, impedance gains (`imp_kp`/`imp_kd`), safety limits (`max_torque_nm`, `max_velocity_rads`),
  and calibration output (`hard_min/max_rad`, `safe_min/max_rad`). `01_calibrate_limits.py`
  rewrites the calibration fields in place via **regex substitution on the raw file text**
  (`re.sub` per key), not a YAML dump — this preserves comments/formatting, but means any script
  patching config must follow the same approach rather than round-tripping through `yaml.dump`.
  Joint stiffness = `imp_kp × gear_ratio²` (= `imp_kp × 729` for this rig).

- `scripts/` — numbered, standalone, directly-runnable programs (no shared script-level library;
  each duplicates its own `load_cfg()`/`load_limits()` helpers). There is currently no 03_* script.
  - `00_wizard.py` — curses TUI, the primary entry point (also reachable as `python -m
    prosthesis_leg` via `__main__.py`, or the `prosthesis-wizard` console-script from
    `pyproject.toml`). Defines a `STEPS` list where each step has `ready`/`done`/`action`
    predicates gating progression — e.g. gesture steps are locked until calibration exists *and*
    the joint's current position is inside the safe range. Runs each numbered script as a child
    `subprocess` when a step is selected; reloads config after each step returns since calibration
    may have updated it.
  - `01_calibrate_limits.py` — enables impedance with `kp=kd=0` (motor becomes freely
    back-drivable — this cancels cogging, so **impedance must be enabled**, not just powered off,
    for the joint to move by hand). Tracks min/max encoder position as the user manually sweeps
    the joint to both hard stops, then derives `safe_min/max_rad` by insetting `joint_margin_deg`
    (converted joint° → motor rad via gear ratio) and patches `config/default.yaml`.
  - `02_smoke_impedance_hold.py` — first-order "does it hold position" check; requires
    calibration + current position in-range, clamps target to safe limits.
  - `04_gesture_sweep.py` / `05_gesture_sine.py` / `06_gesture_gait.py` — increasingly complex
    motion generators, all sharing the same conventions: `--vel` is joint rad/s by default
    (`--motor-vel` switches to motor rad/s), an inner margin (`--margin-deg-joint`, default from
    `joint_margin_deg`) insets the safe range further before computing sweep targets, and a
    control loop that clamps commanded position, checks a position-out-of-bounds trip
    (`SAFETY_POS_MARGIN` beyond safe limits) and a torque trip (`max_torque_nm × 1.5`), and always
    disables the drive in a `finally` block on exit/Ctrl+C/safety trip.
  - `06_gesture_gait.py` specifically encodes gait waveforms as normalized `(phase, offset)`
    waypoint tables per profile (`hip`, `ankle`, `rock` in the `PROFILES` dict), cosine-interpolated
    between waypoints, and on start scans the profile to find the phase closest to the joint's
    actual current position so playback begins without a jerk.

- `logs/calibration_limits.json` — a point-in-time snapshot written from a past calibration run;
  informational/audit only, `config/default.yaml` is the value actually read by scripts.

## Conventions worth knowing before editing

- Velocity arguments across gesture scripts are **joint-space rad/s by default**; motor-space
  values require gear-ratio multiplication (`motor_vel = joint_vel * gear_ratio`) and the
  `--motor-vel` flag flips the interpretation instead of adding a second argument.
- Every control loop distinguishes `safe_min/max_rad` (from calibration, hard boundary) from a
  further-inset "target" range (safe range minus an additional margin) — motion targets are always
  computed against the inset range, never directly against the calibrated safe limits.
- Position/torque safety trips are duplicated per-script rather than factored into
  `mab_interface.py`; if you add a new gesture script, follow the existing trip-check pattern
  (`SAFETY_POS_MARGIN`, `TORQUE_TRIP = max_torque_nm * 1.5`) rather than inventing a new one.
