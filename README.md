# Edilkamin for Home Assistant

[![Tests](https://github.com/algra4/ha-edilkamin/actions/workflows/tests.yml/badge.svg)](https://github.com/algra4/ha-edilkamin/actions/workflows/tests.yml)
[![Dependabot Updates](https://github.com/algra4/ha-edilkamin/actions/workflows/dependabot/dependabot-updates/badge.svg)](https://github.com/algra4/ha-edilkamin/actions/workflows/dependabot/dependabot-updates)
[![CodeQL](https://github.com/algra4/ha-edilkamin/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/algra4/ha-edilkamin/actions/workflows/github-code-scanning/codeql)



- [Edilkamin for Home Assistant](#edilkamin-for-home-assistant)
  - [Available sensors](#available-sensors)
    - [Binary sensors](#binary-sensors)
    - [Climate](#climate)
    - [Fan](#fan)
    - [Sensors](#sensors)
    - [Switches](#switches)
  - [Installation](#installation)
    - [Installation via HACS (recommended)](#installation-via-hacs-recommended)
  - [Automations](#automations)
    - [Send notification when the tank is empty](#send-notification-when-the-tank-is-empty)
    - [Send notification whe the tank has been refill](#send-notification-whe-the-tank-has-been-refill)
    - [Cleaning reminder after N ignitions](#cleaning-reminder-after-n-ignitions)
  - [Tested device](#tested-device)
  - [External dependencies](#external-dependencies)
  - [Thanks](#thanks)
  - [Development notes](#development-notes)



![example_integration](doc/edilkamin.png)


> [!WARNING]  
> If the API changes, I can't guarantee that the integration will continue to work.

## Available sensors

### Binary sensors

| Name    | Description |
| -------- | ------- |
| `Check configuration`  | Check if the pellet stove is available via api   |
| `Tank`  | Give the information if the pellet stove must be refill or not   |

### Climate

The climate entity is able to:
- select the target temperature
- switch the mode
  - off
  - heat
- select the preset
  - auto
  - manual p1
  - manual p2
  - manual p3
  - manual p4
  - manual p5
- control the main fan

### Fan
The Integration creates the number of fans depending on the pellet stove

| Name    | Description |
| -------- | ------- |
| `Fan ${index}`  |  Manage the fan   |

### Sensors

| Name    | Description | Unit
| -------- | ------- | ------- |
| `Temperature`  |  The actual temperature   | celsius |
| `Buffer temperature` | Buffer tank water temperature, when reported by the stove | celsius |
| `Boiler temperature` | Boiler water temperature, when reported by the stove | celsius |
| `Fan ${index}`  |  The fan speed  | int |
| `Nb alarms`  |  The number of alarms | int |
| `Actual power`  |  The pover of the pellet stove | int |
| `Operational phase`  |  The phase of the pellet stove | Off, Ignition, On, Shutdown, Cooling, Alarm, Final cleaning, Unknown |
| `Autonomy`  |  Time remaining before the pellet stove turns off if no pellets are added | minute |
| `Power ons`  |  Number of times the pellet stove has been turn on | int |
| `Daily schedule` | Today's programmed chrono slots; state is `enabled` or `disabled` | enum |
| `P1 working hours` ... `P5 working hours` | Lifetime working time at each power level | h |
| `Total working hours` | Sum of all five lifetime working-time counters | h |

Working hours come from `nvm.total_counters.p1_working_time` through
`p5_working_time`, without conversion. The hour unit was checked against the
physical remote control of a Pellkamin 10 evo plus; other models have not been
independently verified. These duration sensors use `total_increasing` because
they accumulate operating time; Home Assistant treats a decrease as a new meter
cycle. Missing or invalid counters make the affected sensor unavailable, never
zero. The total requires all five counters, including explicitly reported zeros.
The total covers P1-P5 working time, not necessarily every operating phase.
Resettable `nvm.service_counters` are deliberately not used or exposed: they must
not be mixed with lifetime hours, and their reset semantics need separate validation.

#### Daily schedule

The read-only `Daily schedule` sensor exposes the stove's programmed day for dashboards
and templates. It reuses the existing coordinator data and does not make extra cloud
requests or change the stove's program. If the selected weekly schedule is absent or
malformed, or the cloud update fails, the sensor is unavailable rather than showing an
empty/off program. Devices without chrono data therefore expose an unavailable sensor.

Attributes:

| Attribute | Meaning |
| --------- | ------- |
| `date` | Day represented, as `YYYY-MM-DD` in Home Assistant's configured time zone |
| `timezone` | Home Assistant's configured time zone |
| `slots` | 48 half-hour values: index 0 is 00:00–00:30, index 1 is 00:30–01:00, …, index 47 is 23:30–24:00 |
| `periods` | Consecutive equal slots grouped as `{start, end, mode}`; local `HH:MM` times from `00:00` to `24:00` |
| `chrono_active` | Whether the stove's chrono program is enabled |
| `is_auto` | `true` selects `temperature_ranges`; `false` selects `power_ranges` |
| `economy_temperature` | Programmed Economy setpoint, if reported by the stove |
| `comfort_temperature` | Programmed Comfort setpoint, if reported by the stove |

In automatic mode, slot values are `0` (off), `1` (Economy), and `2` (Comfort).
In manual mode, values are `0` (off) and `1`–`5` (power levels). The source weekly
arrays are ordered Monday through Sunday, with 48 values per day. Disabling chrono
retains the programmed slots for inspection; it does not erase them. The day switches
on the next coordinator update after local midnight (normally within 15 seconds).
Slots represent wall-clock half-hours, so daylight-saving transition days still have
48 entries; they are not a list of 48 unique UTC intervals. A programmed slot describes
the requested schedule, not whether the stove is currently burning or in standby.

`periods` makes the saved on/off times directly readable without converting slot
indexes in dashboard templates. Each period includes its `start` and excludes its
`end`. Boundaries are always whole or half hours, formatted with leading zeros.
The periods cover the full day without gaps or overlaps, including off periods;
the final period ends at `24:00`, not `00:00`. Equal values are merged only when
adjacent, never across midnight or across another mode. Times are wall-clock
labels in `timezone`, not UTC timestamps, including on DST transition days.

Modes are `off`, `economy`, `comfort` in automatic mode and `off`, `power_1`
through `power_5` in manual mode. `chrono_active` remains independent: when chrono
is disabled, both `slots` and `periods` still describe the saved schedule.

For example, a day starting with `[0, 0, 1, 1, 2, 2]` and off for the remaining
42 slots exposes:

```json
[
  {"start": "00:00", "end": "01:00", "mode": "off"},
  {"start": "01:00", "end": "02:00", "mode": "economy"},
  {"start": "02:00", "end": "03:00", "mode": "comfort"},
  {"start": "03:00", "end": "24:00", "mode": "off"}
]
```

Example template listing the saved time ranges (replace the entity ID with yours):

```jinja2
{% for period in state_attr('sensor.edilkamin_stove_daily_schedule', 'periods') or [] %}
  {{ period.start }}–{{ period.end }}: {{ period.mode }}
{% endfor %}
```

The raw `slots` attribute remains available. Example current-slot template:

```jinja2
{% set slots = state_attr('sensor.edilkamin_stove_daily_schedule', 'slots') %}
{% if has_value('sensor.edilkamin_stove_daily_schedule') and slots is not none %}
  {{ slots[now().hour * 2 + now().minute // 30] }}
{% else %}
  unavailable
{% endif %}
```

### Switches

| Name    | Description |
| -------- | ------- |
| `Airekare`  |  Switch the airekare mode   |
| `Chrono mode` | Switch the chrono mode     |
| `Relax mode`    | Switch the relax mode    |
| `Stand by mode`    | Switch the stand by mode. <br> When the Stand-by function is active, in the automatic and crono modes, the product switches off once the temperature set-point is reached and turns on again when the room temperature drops below the chosen value    |


## Installation

Requires Home Assistant 2026.3.0 or later.

### Editing a weekly chrono schedule

The `edilkamin.set_schedule` action permanently replaces a time range on one or
more weekdays. Select exactly one Edilkamin stove using a device or entity target. The action
remains registered during entry reloads; unloaded targets raise a translated error. Editing currently requires automatic mode and matching
`temperature_ranges` / `power_ranges` representations in the cloud response.
These fields are not assumed to be independent programs: a write may update
both representations of the same schedule. Manual power scheduling is not
supported by this action yet.

```yaml
action: edilkamin.set_schedule
target:
  device_id: YOUR_EDILKAMIN_DEVICE_ID
data:
  days: [monday, tuesday, wednesday, thursday, friday]
  start: "06:00"
  end: "08:30"
  mode: comfort
  preview_only: true
```

Use `off`, `economy`, or `comfort`. Times are local half-hour labels; the end
is exclusive. The HA time selector uses `00:00` to mean the end of the selected
day; legacy YAML `24:00` remains supported as an end only. Seconds must be zero. Split overnight ranges
into two actions. To rebuild a complete day, first set `00:00`–`24:00` to `off`,
then add its economy/comfort ranges. Other days and unselected slots are kept.
The saved weekly plan is edited even if chrono is disabled; the action does
not enable chrono, change temperatures, switch operating modes, or send a power
command. Changes recur weekly and remain in effect until edited again.

With `preview_only: true`, the response lists the zero-based weekly indices
that would change and no command is sent. Omit it or set it to `false` to save.
An already matching range is a no-op. The action can optionally return a response
(`preview`, `unchanged`, `verified`, or `verified_with_warning`).

Before a write, the action fetches a fresh full week and saves `before.json`,
`request.json`, and `proposed-command.json` under
`<config>/edilkamin-backups/<MAC>/schedule-<UTC>-<ID>/`. HA
helpers write the JSON files atomically. Keep the last 20 edit folders per
stove; unrelated folders, other stoves and legacy flat backups are untouched. Another cloud read checks for
concurrent edits before sending the full 336-slot array. The cloud offers no
atomic compare-and-set operation, so avoid simultaneous schedule editors.
Requests are serialized per stove. A full readback verifies the expected data,
including the other representation and unchanged chrono settings; the outcome
is recorded in `result.json`. Backups contain schedule data, not account tokens.

If a command times out or readback differs, the action raises an error and keeps
the backup. It does not blindly retry or restore a whole week over possible
subsequent edits: inspect the saved plan in The Mind before trying again. This
action uses the existing cloud account and adds no periodic polling.

If the write is confirmed but the cloud leaves `power_ranges` unchanged, the
response is `verified_with_warning` with `warning: representations_differ`.
HA also logs an explicit warning: later edits are refused until the two
representations match again. Inspect/correct the saved plan in The Mind before
trying again. This outcome is not silently reported as ordinary success.
The daily schedule sensor's `last_schedule_edit` attribute exposes the latest
result, including the warning or an uncertain write. No account tokens are stored.

The action checks the complete chrono metadata during verification deliberately:
a concurrent app edit can make an otherwise applied command unconfirmed. It
does not overwrite or roll back that edit. Avoid using both editors simultaneously.

Allow enough time in blocking automations: two cloud reads can take 20 seconds
each, then the command up to 20 seconds and readback polling up to 45 seconds
(about 105 seconds total), followed by a best-effort refresh of up to 20 seconds.
Waiting for another edit or backup storage adds time; this is not an overall
hard timeout. Use suitable automation modes/timeouts and `continue_on_error`
if a failure should not stop later actions. The command is never blindly retried.
Input validation runs once at the action boundary, including HA-compatible
templated booleans such as `preview_only: "false"`.


#### One-off windows with automatic restoration

Add `auto_restore: true` to change exactly one occurrence on one weekday.
The action resolves the next occurrence that has not ended yet; optional
`date: YYYY-MM-DD` selects it explicitly and must match that weekday.
For example, a dashboard can calculate `days` and `date` dynamically:

```yaml
action: edilkamin.set_schedule
target:
  device_id: YOUR_EDILKAMIN_DEVICE_ID
data:
  days: ["{{ ['monday','tuesday','wednesday','thursday','friday','saturday','sunday'][now().weekday()] }}"]
  date: "{{ now().date().isoformat() }}"
  start: "23:30"
  end: "24:00"
  mode: comfort
  auto_restore: true
```

The selected date must be within seven days and its end must still be in the
future. A date seven days ahead is refused if the same weekly blocks would
still apply today. Times use Home Assistant's configured time zone. The
nonexistent boundaries at the spring DST transition are rejected; an ambiguous
autumn end uses the second occurrence. The stove's 48-slot format cannot
address the two occurrences separately. A future window is saved to the stove
immediately; restoration at its end makes it one-off. Without `auto_restore`,
the action keeps its permanent weekly behavior.

Differences between cloud representations that exactly match durable pending
windows are accepted while those records exist. Unexplained differences still
block writes/restoration and leave recovery pending.

Only actually changed slots are owned by a temporary window. Previews and
no-ops do not create recovery records. Overlapping writes to owned slots are
refused, including permanent edits; independent windows are supported.
Before the initial command, original values, applied values, window ID and
UTC deadline are saved in Home Assistant's `.storage`, separately per config
entry. Recovery resumes on integration load, including overdue windows after
a restart. Recovery backups are protected from retention cleanup while pending; the last
20 recent edits per stove are retained in addition to any protected backups.

At the deadline a fresh cloud read is checked. Original values replace only
slots still equal to this window's applied value. Other slots, updated targets
and distinguishable later edits remain untouched. Already restored slots need
no command. Restoration has its own backup, concurrency check and readback.
The cloud has no revision token: an external edit to the exact same value is
indistinguishable, and simultaneous edits between the final read and write
cannot be ruled out. Avoid concurrent schedule editors.

Home Assistant and cloud access are required at the deadline; this is not a
device-side expiration guarantee. Offline service, manual mode, unexplained
data divergence or storage errors leave recovery pending and retry after 30
seconds, always reading before deciding to write. A timed-out command is never
blindly replayed. Unloading cancels the local timer/task but retains recovery
data. With no pending windows there is no additional polling.

The `Daily schedule` sensor adds `temporary_windows` (ID, date, start, end,
mode, UTC `restore_at`, phase and last error type) and `last_schedule_edit`.
The action response also includes resolved date/deadline and window ID.
These describe recovery status; `chrono_active`, `slots` and `periods` retain
their existing meanings. A pending recovery should be checked in The Mind
if Home Assistant cannot reconnect.


Click on this button:

[![Open your Home Assistant instance and open the repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=algra4&repository=ha-edilkamin&category=integration)


### Installation via HACS (recommended)
1. Ensure HACS is installed.
1. Add this repo (https://github.com/algra4/ha-edilkamin) has custom repo ([HACS how-to](https://hacs.xyz/docs/faq/custom_repositories))
1. Search for and install the "Edilkamin" integration
2. Restart Home Assistant
3. In the home assistant configuration screen click on Integrations.
4. Click on the + icon to add a new integration.
5. Search for `Edilakmin` and select it.
6. Enter the mac address and your edilkamin username and password.

<details>
  <summary>Manual Installation</summary>
  
  1. Download the latest release.
  2. Extract the files and move the `edilakmin` folder into the path to your custom_components. e.g. /config/custom_components.
  3. Restart Home Assistant
  4. In the home assistant configuration screen click on Integrations.
  5. Click on the + icon to add a new integration.
  6. Search for `Edilakmin` and select it.
  7. Enter the mac address of the pellet stove name and click Submit.
</details>


## Automations

### Send notification when the tank is empty

```yaml
alias: Tank empty
triggers:
  - type: problem
    device_id: f892184070f74cfbf812bb4000cd1c58 # id of the Edilkamindevice
    entity_id: be3da6cdd182ec44f8ac6ba68e28997e # id of the binary_sensor tank 
    domain: binary_sensor
    trigger: device
actions:
  - action: notify.notify
    metadata: {}
    data:
      message: The pellet tank is almost empty, so it's time to feed it.
      title: 🔥 Pellet stove 🔥
mode: single

```

### Send notification whe the tank has been refill

```yaml
alias: Tank full
triggers:
  - type: no_problem
    device_id: f892184070f74cfbf812bb4000cd1c58 # id of the Edilkamindevice
    entity_id: be3da6cdd182ec44f8ac6ba68e28997e # id of the binary_sensor tank 
    domain: binary_sensor
    trigger: device
actions:
  - action: notify.notify
    metadata: {}
    data:
      message: The pellet tank has been filled
      title: 🔥 Pellet stove 🔥
mode: single
```

### Cleaning reminder after N ignitions

Pellet stoves need their burn pot cleaned every few ignitions. The integration exposes a "Power ons" sensor that counts every ignition, so Home Assistant can remind you when it's time and reset the count once you've done it.

How it works:

1. Each ignition bumps the stove's "Power ons" counter.
2. A template sensor computes ignitions since the last cleaning.
3. When that number reaches your threshold, every phone you list gets a notification with a "Nettoyé ✅" (cleaned) button.
4. Pressing that button, or a button on your dashboard, stores the current counter as the new starting point. The count goes back to 0.

If you ignore the reminder, it comes back at each ignition with the updated count until you confirm. The stove itself is never touched.

The entity names and notification texts below are in French because that's how I run it at home. Rename them freely, just keep the entity IDs consistent across the sensor, the automation and the cards.

#### What you need

- This integration, with the "Power ons" sensor enabled. Find its entity ID under Settings > Devices & services > Entities, search "Power ons". Below it is `sensor.power_ons`. Replace it if yours differs.
- The Home Assistant Companion app on each phone that should get the reminder. Each phone has a notify action named `notify.mobile_app_<device_name>`. Check Developer tools > Actions to find yours.
- Mushroom cards (HACS) for the dashboard part. Optional.

#### 1. Create the helpers

Settings > Devices & services > Helpers > Create helper.

| Type | Name | Settings |
|---|---|---|
| Number | `Pellet allumages dernier nettoyage` | Min 0, max 1000000, step 1, display mode "Input field" |
| Number | `Pellet seuil nettoyage` | Min 1, max 50, step 1, unit `allumages`, display mode "Slider" |
| Button | `Pellet nettoyage fait` | Icon `mdi:broom` |

The first number stores the ignition count at the last cleaning, the second is the reminder threshold, and the button confirms a cleaning from the dashboard.

Leave "Initial value" empty on both numbers. With an initial value set, Home Assistant resets the helper to that value on every restart and you lose your count.

Then set the two numbers once, from the entity dialog or Developer tools > Actions with `input_number.set_value`:

- `input_number.pellet_seuil_nettoyage` to your threshold. I use 4.
- `input_number.pellet_allumages_dernier_nettoyage` to the current value of `sensor.power_ons`, right after you clean the stove.

#### 2. Create the "ignitions since cleaning" sensor

Helpers > Create helper > Template > Template a sensor.

- Name: `Pellet allumages depuis nettoyage`
- State template:

  ```jinja
  {{ [ (states('sensor.power_ons') | int(0)) - (states('input_number.pellet_allumages_dernier_nettoyage') | int(0)), 0 ] | max }}
  ```

- Unit of measurement: `allumages`
- State class: Measurement
- Advanced options > Availability template:

  ```jinja
  {{ has_value('sensor.power_ons') and has_value('input_number.pellet_allumages_dernier_nettoyage') }}
  ```

This gives `sensor.pellet_allumages_depuis_nettoyage`. The `max` with 0 keeps it from going negative if someone types a wrong value in the helper.

#### 3. Create the automation

Settings > Automations > Create automation > three dots > Edit in YAML, then paste this. Replace the two `notify.mobile_app_...` actions with your own phones, and add or remove blocks to match how many phones you have.

```yaml
alias: "Pellet : rappel nettoyage"
description: >-
  Reminds you to clean the stove when sensor.pellet_allumages_depuis_nettoyage
  reaches input_number.pellet_seuil_nettoyage. Confirm with the notification
  button or input_button.pellet_nettoyage_fait.
mode: queued
triggers:
  - trigger: state
    entity_id: sensor.pellet_allumages_depuis_nettoyage
    not_from: [unavailable, unknown]
    not_to: [unavailable, unknown]
    id: allumage
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: PELLET_NETTOYE
    id: confirme_notification
  - trigger: button.pressed
    target:
      entity_id: input_button.pellet_nettoyage_fait
    id: confirme_bouton
conditions: []
actions:
  - choose:
      - alias: "New ignition: remind if the threshold is reached"
        conditions:
          - condition: trigger
            id: allumage
          - condition: not
            conditions:
              - condition: numeric_state
                entity_id: sensor.pellet_allumages_depuis_nettoyage
                below: input_number.pellet_seuil_nettoyage
        sequence:
          - variables:
              message: >-
                {{ states('sensor.pellet_allumages_depuis_nettoyage') }}
                allumages depuis le dernier nettoyage, pense à nettoyer le poêle.
          - action: notify.mobile_app_phone_one
            data:
              title: "🔥 Pellet 🔥"
              message: "{{ message }}"
              data:
                tag: pellet_nettoyage
                actions:
                  - action: PELLET_NETTOYE
                    title: "Nettoyé ✅"
          - action: notify.mobile_app_phone_two
            data:
              title: "🔥 Pellet 🔥"
              message: "{{ message }}"
              data:
                tag: pellet_nettoyage
                actions:
                  - action: PELLET_NETTOYE
                    title: "Nettoyé ✅"
      - alias: "Cleaning confirmed: reset the count"
        conditions:
          - condition: trigger
            id:
              - confirme_notification
              - confirme_bouton
        sequence:
          - action: input_number.set_value
            target:
              entity_id: input_number.pellet_allumages_dernier_nettoyage
            data:
              value: "{{ states('sensor.power_ons') | int(0) }}"
          - action: notify.mobile_app_phone_one
            data:
              title: "🔥 Pellet 🔥"
              message: "Nettoyage noté, merci ! Le décompte repart de zéro."
              data:
                tag: pellet_nettoyage
          - action: notify.mobile_app_phone_two
            data:
              title: "🔥 Pellet 🔥"
              message: "Nettoyage noté, merci ! Le décompte repart de zéro."
              data:
                tag: pellet_nettoyage
```

A few details worth knowing:

- The automation triggers on the template sensor, not on `sensor.power_ons`. Triggering on the raw counter can run before the template sensor has updated, so the check would read the old value.
- `not_from` and `not_to` skip changes to or from `unavailable`. The cloud connection drops now and then, and without them a reconnect would fire a reminder.
- The numeric state condition reads "not below the threshold", which means "greater than or equal". `above` would mean strictly greater.
- Both notifications share the `tag` `pellet_nettoyage`. The confirmation replaces the reminder on the phone instead of piling up.
- `button.pressed` on an `input_button` needs Home Assistant 2026.9 or later. On older versions, use a state trigger on `input_button.pellet_nettoyage_fait` instead.
- Each trigger has its own ID, and the confirmation branch lists both. Since 2026.10 the automation editor warns when two triggers share an ID.
- `mode: queued` so a confirmation pressed while a reminder is still being sent isn't dropped.

#### 4. Dashboard cards (optional)

Three Mushroom cards in a row. Add them to any view.

```yaml
type: horizontal-stack
cards:
  - type: custom:mushroom-template-card
    entity: sensor.pellet_allumages_depuis_nettoyage
    primary: Depuis nettoyage
    secondary: >-
      {{ states('sensor.pellet_allumages_depuis_nettoyage') }} /
      {{ states('input_number.pellet_seuil_nettoyage') | int(0) }} allumages
    icon: mdi:fire-circle
    color: >-
      {% set n = states('sensor.pellet_allumages_depuis_nettoyage') | int(0) %}
      {% set s = states('input_number.pellet_seuil_nettoyage') | int(4) %}
      {% if n >= s %}red{% elif n >= s - 1 %}orange{% else %}green{% endif %}
    vertical: true
    tap_action:
      action: more-info
  - type: custom:mushroom-template-card
    entity: input_button.pellet_nettoyage_fait
    primary: Nettoyage fait
    secondary: Remettre à zéro
    icon: mdi:broom
    color: blue
    vertical: true
    tap_action:
      action: perform-action
      perform_action: input_button.press
      target:
        entity_id: input_button.pellet_nettoyage_fait
      confirmation:
        text: Confirmer que le poêle a été nettoyé ?
    hold_action:
      action: more-info
  - type: custom:mushroom-entity-card
    entity: input_number.pellet_seuil_nettoyage
    name: Seuil rappel
    icon: mdi:counter
    icon_color: grey
    layout: vertical
    secondary_info: state
    tap_action:
      action: more-info
```

The first card shows ignitions since cleaning against the threshold. It turns green, then orange one ignition before the threshold, then red. The second card resets the count and asks for confirmation so a stray tap doesn't reset it. The third adjusts the threshold.

#### Testing it

Set the threshold to 1 from the "Seuil rappel" card. The next ignition sends the reminder. Press "Nettoyé ✅" on the phone and check that "Depuis nettoyage" drops to 0. Put the threshold back afterwards.

#### Removing it

Delete the automation, the template sensor, the three helpers and the cards. Nothing else depends on them.

## Tested device

- Myrna 
  - motherboard : `1.58.201215a` - `1.0.200824a`
  - wifi_ble_module : `1.0_20` - `1.0.200824a`
 
- Blade H
  - platine firmware : `4.1.240802a`
  - core control pan : `4.1.241010a`

## External dependencies

- This project uses the  [edilkamin.py](https://github.com/AndreMiras/edilkamin.py) under MIT licence thanks to @AndreMiras

## Thanks
- thanks to [@nghaye](https://github.com/nghaye/ha-edilkamin) for some inspiration to improve integration

## Development notes

- Home Assistant installs this integration's runtime dependencies from `custom_components/edilkamin/manifest.json` when the integration is loaded.
- For local development and CI, dependencies are managed with `pyproject.toml` and `uv`.
  - Install dev dependencies: `uv sync`
  - Run tests: `uv run pytest -v`
- Linting/formatting uses Ruff (replacing flake8 and isort). Basic commands:
  - Lint: `uv run ruff check .`
  - Format (optional): `uv run ruff format .`

