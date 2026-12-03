# Changelog

## 1.0.1 (2026-12-03)

- **Homedial:** uses Home Assistant's new temperature names on Home Assistant 2026.11 and later, so the
  "deprecated temperature_unit" warning is gone and Homedial keeps working after Home Assistant 2027.11.
  Older Home Assistant versions (2026.2 and later) work as before. No change to how Homedial controls the thermostat.
- **New icon:** Dial, the Homedial helper, now shows in Home Assistant once Homedial is installed. The icon files
  in `brand/` are not covered by the Apache License 2.0 (see `brand/LICENSE` and NOTICE).
- README: a shorter first screen, and the protected-room line now says it works while cooling, as long as Home
  Assistant and your sensors are working.
- Extras and Homedial Backdrop: no changes; the version number moves to 1.0.1 to match.

## 1.0.0 (2026-11-26)

First public release: Homedial 1.0.0, extras 1.0.0 and Homedial Backdrop 1.0.0, free under the
Apache License 2.0.

- **Homedial:** room blending, a protected-room floor, freeze and overheat guards, gentle
  write pacing that survives restarts, humidity help in Cool, and a Reason sensor in plain words.
- **Extras:** Auto heat/cool around one target, fan timers, and an on-screen safety alert for Homedial Backdrop.
- **Homedial Backdrop:** 72 themes, including Directive Labs Navy (the default), Light, Dark and Calm, plus Seasons,
  Holidays, Travel postcards, a Line of the day and one card for the whole thermostat.
- Install through HACS or Marketplace (custom repository) or by hand. Downloads for the extras and Backdrop are on the
  Releases page.
- Formerly DLabs Thermostat and DLabs Core (private beta).
