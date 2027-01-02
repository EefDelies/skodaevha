# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
The version number follows the `ennie_laadkosten` component (`custom_components/ennie_laadkosten/manifest.json`).

## [Unreleased]

### Changed

- Yearly overview: `script.ennie_km_jaaroverzicht_vastleggen` (interim and the final one on 31 December at 23:55) also saves the year's ERE figures (kWh charged at home, number of certificates, renewable share, price, gross, fee and net revenue) in the same line of `todo.ennie_jaaroverzichten`, before the ERE period restarts on 1 January. Without `packages/ere_certificaten.yaml` the line stays as it was.
- Laadadvies tile: "Wachten op lagere prijs" now shows when the price first drops to or below the set maximum, for example "(vanaf 03:00)" or "(vanaf morgen 02:00)". It uses the hourly all-in price from the Nord Pool quarter-hour prices (`sensor.nord_pool_grafiekprijzen`), the same calculation as the smart charging. Nothing is added when no such hour is known yet.

### Fixed

- Zaptec Go 2 card: the values (sessions, meter reading, phase currents) were white; they are now green like the values in the other sections.

## [3.1.0] - 2026-12-14

### Added

- "Stoppen voor vertrek" tile in the dashboard header (between the charging status and "Gegevens bijgewerkt"; a full-width row on mobile), shown only while the Zaptec is charging (not while the car waits for a better price). Tapping it asks for confirmation; afterwards the tile turns green ("Laden gestopt · Haal de stekker eruit"). It runs `script.ennie_laden_stoppen_voor_vertrek` (new package `packages/ennie_vertrekken.yaml`): ends manual charging if active, turns automatic charging off temporarily so smart charging does not restart, stops the Zaptec and sends a phone notification when you can unplug. The automation `ennie_vertrekstop_herstellen` turns automatic charging back on once the cable is out of the Zaptec, the car has left home, or after 2 hours if you did not leave.

### Fixed

- Price chart ("Stroomprijs" view): the tooltip formatter now works, so hovering a bar shows the all-in price as `€ x.xxx/kWh`. The key under `apex_config.tooltip` was `'true'` instead of `'y'` (YAML reads a bare `y:` as a boolean). Tested with apexcharts-card v2.3.0.

## [3.0.0] - 2026-12-07

### Breaking changes

Version 3.0 drops the custom MySkoda integration completely: the dashboard, the packages and the automations now only use the official Škoda integration (Home Assistant 2026.12 or later). MySkoda no longer works because Škoda closed the old API to unofficial clients.

**Upgrading from 2.x**

1. Install the official [Škoda](https://www.home-assistant.io/integrations/skoda/) integration if you have not already (needed since 2.5.0 for the packages).
2. Replace the `oprit_enyaq_*` entity IDs in `dashboard/ennie-dashboard.yaml` and `packages/` with the entity IDs of your own car, then re-import the dashboard.
3. Set `input_number.ennie_accucapaciteit` (net battery capacity) on the dashboard; the new charging-speed sensor needs it.
4. Remove the automation `Ennie - Automatisch wakker maken` if it is still in your setup, and remove the MySkoda integration (Settings > Devices & services, then uninstall it from HACS/Marketplace).
5. The dashboard no longer has the "Bediening" section (lock/unlock, flashing lights, horn, climate timers): the official integration cannot do these yet.

### Added

- `sensor.ennie_skoda_laatst_bijgewerkt` (in `packages/ennie_slim_laden.yaml`): the last time the official Škoda integration fetched data for the car (latest `last_reported` of its entities, re-evaluated every minute). Replaces MySkoda's "last updated" sensor on the dashboard.
- `sensor.ennie_laadsnelheid`: estimated charging speed in km/h, calculated as charging power (Zaptec at home, otherwise the car) times km per kWh (current range divided by battery level × `input_number.ennie_accucapaciteit`). Replaces MySkoda's charging-speed sensor on the dashboard; charging losses are not taken into account.

### Changed

- Dashboard moved from MySkoda to the official Škoda integration: charging state, power, charge type, remaining charging time, charge limit, battery level, range, odometer, cable, lock state, climate control, location and the charging switch now use the `oprit_enyaq_*` entities. MySkoda's connection state is replaced by `binary_sensor.ennie_skoda_gegevens_actueel`.
- The remaining-charging-time tile handles the official `time_to_full_charge` sensor, which is a timestamp instead of a number of minutes.
- The car picture with individual doors and windows is replaced by a list of doors, windows, boot, bonnet, lock and lights: red when open/unlocked/on, green when closed/locked/off. The official integration only reports doors and windows as a group.
- The car info tile now shows data actuality, last update, odometer, charging cable and location; outside temperature, next service, software version, connection state and charging-cable lock (MySkoda only) are removed.
- README: MySkoda is no longer needed; nothing in the packages or the dashboard references it any more.

### Removed

- The "Bediening" (controls) section of the dashboard: lock/unlock, flashing lights, horn and the two climate timers only worked through MySkoda. The climate control tile, which uses the official integration, has moved to the "Deuren, ramen en carrosserie" section.
- `Ennie - Automatisch wakker maken` (`ennie_automatisch_wakker_maken`): waking the car was only possible through MySkoda, which no longer works.

### Fixed

- Doors/windows list on the dashboard showed `ButtonCardJSTemplateError`: the template declared a variable named `html`, which button-card already provides.
- Doors/windows list was narrow and pushed to the right; it now uses the same layout and spacing as the vehicle info tile next to it.

## [2.5.0] - 2026-12-07

### Changed

- README updated for the move to the official Škoda integration: requirements (Home Assistant 2026.12, official integration for the packages, MySkoda optional), which parts still use MySkoda (most dashboard tiles, wake-up, odometer in the yearly overview), the entity table and the Zaptec button entities.
- Car data now comes from the official Škoda integration (Home Assistant 2026.12) instead of the MySkoda custom integration, which is end-of-life. `packages/ennie_slim_laden.yaml` and `packages/ennie_kilometers.yaml` now use `sensor.oprit_enyaq_battery_state_of_charge`, `sensor.oprit_enyaq_mileage`, `sensor.oprit_enyaq_charging_state`, `sensor.oprit_enyaq_charging_power`, `sensor.oprit_enyaq_charge_type`, `binary_sensor.oprit_enyaq_oplaadkabel`, `switch.oprit_enyaq_laden` (backup stop through the car) and `device_tracker.oprit_enyaq` (home/office detection). Rename these to your own entity IDs if your vehicle has a different name.
- The `laadmethode` attribute of `sensor.ennie_laadlocatie` is now `AC`, `DC` or empty (the official `charge_type` sensor also reports `off`/`not_charging`).
- The automatic wake-up still uses MySkoda's `button.skoda_enyaq_activeer_auto`, because the official integration cannot wake the car; without MySkoda that step does nothing. `script.ennie_km_jaaroverzicht_vastleggen` still reads the MySkoda odometer for now.
- The dashboard's battery/range header now uses the official Škoda integration (battery level, electric range rounded to whole km, charging state, cable and location). The connection state and the "last updated" time still come from MySkoda; when that is unavailable, the time of the last battery-level change is shown instead.
- `script.ennie_km_jaaroverzicht_vastleggen` now reads the odometer from the official integration (`sensor.oprit_enyaq_mileage`).
- README: the battery header and the yearly-overview odometer are no longer listed as MySkoda-dependent.

### Fixed

- Zaptec Go 2 card: the icons of the session, meter and phase-current rows were blue; they are now green like the icons in the other sections (red stays for a disconnected or offline charger).
- Zaptec Go 2 card: numbers now use Dutch notation (decimal comma, dot as thousands separator), and the meter reading is rounded to whole kWh.

## [2.4.0] - 2026-11-29

### Added

- Yearly km overview: on 31 December at 23:55 `script.ennie_km_jaaroverzicht_vastleggen` writes the year's final figures (private and business km with their limits, km over the limit and the amount to pay, office days, extra business km, odometer range) as one line per year to `todo.ennie_jaaroverzichten` (a Local To-do list). The script can also be run by hand for an interim figure; the year-end run replaces it. A "Vorige jaren" button in the Kilometers card opens the list on a separate page (`ennie-jaaroverzichten`); accidental tick-offs are undone, like in the trip register.
- Automatic wake-up of the car (`ennie_automatisch_wakker_maken`): presses MySkoda's wake button once when the cable is plugged in and then at most hourly while the Zaptec is charging (at least 55 minutes apart, because Škoda rate-limits wake-ups), so battery data stays fresh during charging.
- `Ennie - Automatisch wakker maken` (`ennie_automatisch_wakker_maken`) is now part of `packages/ennie_slim_laden.yaml` instead of a UI automation. It wakes the car via MySkoda (`button.skoda_enyaq_activeer_auto`) once when the cable is plugged into the Zaptec, and then at most once an hour while the Zaptec is charging (at least 55 minutes between attempts), to stay under Skoda's wake-up rate limit (HTTP 429).

## [2.3.0] - 2026-11-22

### Added

- Backup stop through the car: when the Zaptec is offline it charges on its own fallback current, outside Home Assistant's control. If Ennie then charges at home while it should not (maximum charge level reached, or no favourable price/sun and manual charging off), charging is stopped with the MySkoda `switch.skoda_enyaq_opladen` and a notification is sent. The switch is turned back on once the Zaptec is online again, the cable is unplugged or the car leaves home (`input_boolean.ennie_reserve_stop_actief` tracks whether Home Assistant set the stop).
- Business trip register (`todo.ennie_zakelijke_ritten`, a Local To-do list): each counted office day is added as "<km> km · Automatisch woon- werkverkeer". The "Zakelijke rit toevoegen" tile now opens one form for km, date and remark (`window.ennieRitPopup` in `www/ennie-dashboard.js`), handled by the new `script.ennie_zakelijke_rit_registreren`; trips dated in an earlier year are registered but not added to this year's total. New "Ritregister zakelijk" settings tile opens the list on a separate page (`ennie-ritten`). Editing the list does not change the km totals. A trip that is ticked off by accident is set back to open right away (`ennie_ritregister_vinkje_terugzetten`), so the register works as a log, not a to-do list.
- "Netto accucapaciteit" tile in the settings section (mobile and desktop), with an info popup, so the battery estimate works for other battery packs.
- Charger watchdog (`ennie_lader_bewaking`): when the car is home with the cable plugged in but the Zaptec reports "disconnected" for 5 minutes, send a notification and restart the Zaptec (at most once per 30 minutes; a second occurrence only notifies). Set `notify.mijn_telefoon` to your own phone.
- "Kantoor locatie" settings tile (`input_select.ennie_kantoor_zone`): pick the office zone from a list that is filled automatically with all zones; office days are counted when the car enters that zone. The choice survives restarts.
- `window.enniePopup(title, text)` in `www/ennie-dashboard.js`: a theme-aware info pop-up for short instructions behind an i-icon on dashboard tiles (on "Automatisch laden", "Handmatig laden", "Maximaal laadpercentage", "Maximale all-in prijs", "Effectieve laadprijs", "Zonne-overschot", "Benodigd overschot", "Laden met zon", the Kilometers card, the home/external split in Laadkosten and every tile in the settings section).
- Kilometers card (desktop and mobile): kilometres driven this lease year split into private and business, each against the limit prorated over the days since the lease start, with schedule marker, year-end forecast and remaining km per week.
- `packages/ennie_kilometers.yaml`: helpers for limits, office round-trip distance, extra business km and lease start date; office-day counter driven by entering the chosen office zone; automatic reset on 1 January.
- Settings tiles for the kilometer limits, office round trip, extra business km, office-day counter and lease start date.
- Excess-kilometre charge: private kilometres above the prorated private limit (business kilometres are not charged) multiplied by an adjustable rate per km (`input_number.ennie_km_tarief_meerkm`), shown on the Kilometers card for now and for the year-end forecast (`sensor.ennie_km_bijbetalen`), with a settings tile for the rate.
- "Zakelijke rit toevoegen" input: enter the kilometres of a single business trip and an automation adds them to the yearly extra business total and resets the field; the tile shows when a trip was last added; the total stays editable for corrections.

### Changed

- `www/ennie-pdf-button.js` renamed to `www/ennie-dashboard.js`, because it now holds more than the PDF button (info pop-ups, business trip form). Point your dashboard resource at `/local/ennie-dashboard.js?v=1`. The old file is kept as a small loader for the new one, so an existing `/local/ennie-pdf-button.js` resource keeps working.
- Kilometers card: "Op schema" renamed to "Budget tot vandaag" and "prognose" to "prognose 31 dec"; the info popup now explains the bar, the white marker, the forecast and the km-per-week figure.
- Settings section split into framed groups, like the Laadkosten period cards: "Kosten en vergoeding energie" (energy tax, purchase fee, employer kWh fee, private excess km rate), "Algemeen" (battery capacity, lease start) and "Kilometer registratie" (km limits, office location and return distance, add trip, extra business km, trip register, office days). On mobile the groups are stacked inside the Instellingen expander.
- Laadkosten home/external split: the note "extern geladen telt niet mee in kosten, vergoeding en ERE" moved from the tile into its info popup; the tile only shows the percentage split.
- Smart charging uses the Zaptec stop/resume button entities instead of the deprecated `zaptec.stop_charging` / `zaptec.resume_charging` actions.
- Hero card: at home, a plugged-in cable that the Zaptec does not see now shows "Lader ziet Ennie niet" instead of "Extern aangesloten".
- Settings: tiles renamed to "Inkoopvergoeding stroom" , "kWh-vergoeding werkgever" and "Tarief overschrijding privékilometers".
- Dashboard follows the Home Assistant light/dark mode: all colours on the main view are CSS variables (`--ec-*`) that keep the original dark palette in dark mode and switch to a light palette when the theme background is light (CSS relative colour syntax; older browsers keep the dark palette). The hero image card is unchanged; white text and the PDF button (`www/ennie-dashboard.js`) follow the palette too.
- Settings: the employer compensation ("Vergoeding werkgever") tile now matches the other settings tiles instead of using a tile card with +/- buttons.

### Fixed

- "Maximaal laadpercentage" and "Maximale all-in prijs" tiles: the title ran under the info icon, also on laptop-width screens; the title now keeps space free for the icon and wraps to a second line when needed.
- Settings tiles: on laptop-width screens long titles ran through the tile icon; titles now wrap within the space next to the icon.
- "Extra zakelijke km (totaal)" and "Ritregister zakelijk" tiles did not refresh after adding a trip until the page was reloaded; they now also update on `script.ennie_zakelijke_rit_registreren`.
- Charging overshot the maximum charge level when MySkoda sent no battery update for a long time (e.g. 96% instead of 90%). While charging at home, `sensor.ennie_accupercentage` is now estimated from the Zaptec session energy since the last MySkoda report; each new report resets the estimate. Set the net battery capacity with the new helper `input_number.ennie_accucapaciteit`; at 0 (the default after install) no estimate is made.
- "Resterende laadtijd" tile now shows the time to the dashboard maximum charge level (e.g. "1 u 22 min tot 90%"), scaled from the car's own estimate, which runs to the car's charge limit (usually 100%).
- "Benodigd overschot" tile shows the actual assumed charging power (`sensor.ennie_laadvermogen_aanname`: measured power while charging, otherwise 3 × 230 V × the Zaptec max current) instead of a fixed "11 kW".

## [2.2.0] - 2026-11-15

### Changed
- Dashboard: the *Effectieve laadprijs* tile now turns orange and shows "binnen marge" when the effective price is just above the maximum while `binary_sensor.ennie_zon_maakt_laden_gunstig` is still on (the 3% hysteresis band), instead of showing red while Ennie keeps charging on solar. The tile now also refreshes when that sensor changes.

### Fixed
- Dashboard: the *Laadadvies* tile said "Wachten op lagere prijs" while Ennie was charging on solar surplus. It now shows "Laden met zon gunstig" when `binary_sensor.ennie_zon_maakt_laden_gunstig` is on, and only falls back to comparing the grid all-in price with the maximum price otherwise.

## [2.1.0] - 2026-11-12

### Added
- First public release: Ennie dashboard, smart-charging and manual-charging packages, Nord Pool chart prices, ERE certificates and the `ennie_laadkosten` custom component with PDF expense claims.

[Unreleased]: https://github.com/EefDelies/skodaevha/compare/v3.1.0...HEAD
[3.1.0]: https://github.com/EefDelies/skodaevha/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/EefDelies/skodaevha/compare/v2.5.0...v3.0.0
[2.5.0]: https://github.com/EefDelies/skodaevha/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/EefDelies/skodaevha/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/EefDelies/skodaevha/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/EefDelies/skodaevha/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/EefDelies/skodaevha/releases/tag/v2.1.0
