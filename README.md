# Ecovacs integration with the T90 PRO OMNI fix

A copy of the Home Assistant **2026.12.3** `ecovacs` integration that uses a patched
[deebot-client](https://github.com/salvatore-081/client.py/tree/t90-work-state-18.9.0) for the
DEEBOT T90 PRO OMNI family (classes `twunby`, `k2iwaq` and their aliases).

> **Temporary.** This exists until the fix is merged upstream
> ([DeebotUniverse/client.py#2027](https://github.com/DeebotUniverse/client.py/issues/2027))
> and released with Home Assistant. Then remove it and go back to the built-in integration.

## What it changes

- **Start and room cleaning work**: the robot rejects the `clean` command and `spotArea`
  (`20003 rcp not support`); the patched library uses `clean_V2`, with rooms as
  `freeClean` `1,<room>` elements. `vacuum.start` and `vacuum.clean_area` work again.
- **New binary sensor "Cleaning job"** (device class `running`): on from the start to the
  end of a cleaning job, also while the robot is at the station in the middle of it
  (emptying the dustbin, washing the mop). The vacuum entity shows `docked` in those
  moments, so it cannot tell a pause at the station from the end of the job.

Everything else is the built-in integration, unchanged: entity IDs, unique IDs and the
config entry stay the same.

## Limits

- **Home Assistant 2026.12.3 only.** A custom integration with the same domain replaces the
  built-in one, and this copy does not follow Home Assistant updates. Before updating Home
  Assistant, check this repository for a matching release, or remove the copy.
- **x86_64 (musl) only**: the requirement is a wheel built for the Home Assistant OS / container
  image on x86_64. The wheel is the official deebot-client 18.9.0 wheel with the patched Python
  files; the compiled Rust part is unchanged (`tools/repack_wheel.py` in the library fork).
- Home Assistant installs the wheel from its GitHub release URL at every start.

## Install

1. Marketplace → menu (⋮) → **Custom repositories** → add this repository as an **Integration**.
2. Install it and restart Home Assistant. The log shows a warning that the built-in `ecovacs`
   integration is overridden by a custom one: that is expected.

## Remove

Uninstall it from the Marketplace (or delete `config/custom_components/ecovacs`) and restart.
The built-in integration takes over with the same entities; the new binary sensor becomes
unavailable and can be deleted.

## License

Apache License 2.0, like Home Assistant (see `LICENSE.md`).
