# Example: read-only monitoring for a home automation hub

How a bot adds a new device family to a home automation hub (Home Assistant
style) without ever being able to change a setpoint, unlock or switch anything.

## Requirements
- **Hard requirements:** the device vendor's pairing step needs a code that only the
  person should type. A bot that can change setpoints can also do damage.
- **Skipped on purpose:** "automate it all on day one", "use the cloud API
  because the tutorial did".

## Approach
1. Prefer a **local, built-in integration** over a cloud one: fewer secrets, works offline.
2. The **person types the pairing code**; the bot guides and checks the result.
3. Start **monitoring only**: temperature, humidity, mode, state. Expose no
   control entities, or disable them, until the person asks.
4. Feed the sensors to a separate **read-only usage bot** (energy, charging,
   climate) that reports against a plan limit and warns near it.
5. Any automation that acts (setpoints, charging schedules) is a proposal the
   person approves, one at a time.

## Done check
- Entities appear and update for 24 hours.
- No service call that changes device state exists in the bot's toolset.
- The usage report matches the utility's own number within a small tolerance.

## Possible later additions
Control entities, once monitoring has run clean for a week and the person asks.
