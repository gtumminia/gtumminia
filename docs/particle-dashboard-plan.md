# Particle Baron Dashboard – Phase 1 Kickoff

This document starts the implementation process for a dashboard that can:

1. Receive telemetry from a Particle-based Baron device.
2. Calculate derived parameters.
3. Send commands back to the device.

## 1) Proposed Architecture

```text
Particle Baron Device (Boron/Photon/etc.)
  ├─ publishes telemetry events (JSON)
  ├─ exposes Particle.function("cmd", ...)
  └─ exposes Particle.variable("state", ...)
            |
            v
      Particle Cloud API
            |
            v
   Integration service (Node.js/TypeScript)
  ├─ webhook receiver (optional)
  ├─ polling fallback for product events
  ├─ parameter calculator
  ├─ command dispatcher
  └─ persistence (Postgres or SQLite to start)
            |
            v
       Dashboard Web App (React)
  ├─ live status cards
  ├─ trends/charts
  ├─ alarms and thresholds
  └─ command center (send/ack)
```

## 2) Device Contract (v0)

Use a stable schema so cloud and dashboard are decoupled from firmware internals.

### Telemetry event

- Event name: `baron/telemetry`
- Publish interval: every 15–60s (configurable)
- Payload JSON:

```json
{
  "deviceId": "abc123",
  "ts": 1739999999,
  "fw": "1.0.0",
  "sensors": {
    "tempC": 23.4,
    "humidity": 41.8,
    "batteryV": 3.92,
    "signal": -73
  },
  "state": {
    "mode": "auto",
    "relay": false
  }
}
```

### Command interface

- Particle function: `cmd`
- Command payload examples:
  - `relay:on`
  - `relay:off`
  - `mode:auto`
  - `mode:manual`

Return convention:

- `1` success
- `<0` error

## 3) Derived Parameter Examples

The service computes and stores:

- `batteryPct` from `batteryV` using calibrated min/max.
- `heatIndexC` from temperature + humidity.
- `signalQuality` buckets from RSSI.
- `deviceHealth` score using signal + battery + staleness.

## 4) API Surface (integration service)

- `GET /api/devices` – device list and latest status.
- `GET /api/devices/:id/telemetry?from=&to=` – historical telemetry.
- `GET /api/devices/:id/derived?from=&to=` – historical derived values.
- `POST /api/devices/:id/commands` – send command to Particle function.
- `GET /api/devices/:id/commands` – command history/acknowledgment.

## 5) Security Baseline

- Store Particle tokens in environment variables/secrets manager.
- Never expose Particle access token to browser clients.
- Role-based dashboard actions:
  - Viewer: read only
  - Operator: can send non-critical commands
  - Admin: full control

## 6) Implementation Plan

### Phase 1 (this kickoff)

- Finalize event schema and command contract.
- Create backend skeleton with telemetry normalization and command dispatch module.
- Create dashboard skeleton with devices table and command panel.

### Phase 2

- Add derived parameter engine and historical charts.
- Add audit logging and command acknowledgments.
- Add alerting rules and notification channels.

### Phase 3

- Add OTA workflow integration and fleet-level controls.
- Add predictive health model and maintenance insights.

## 7) Firmware Starter (Particle C++ sketch)

```cpp
// Illustrative snippet only
void setup() {
  Particle.function("cmd", cmdHandler);
  Particle.variable("state", currentState);
}

void loop() {
  static unsigned long lastPub = 0;
  if (millis() - lastPub > 30000) {
    String payload = String::format(
      "{\"deviceId\":\"%s\",\"ts\":%lu,\"sensors\":{\"tempC\":%.2f,\"humidity\":%.2f,\"batteryV\":%.2f,\"signal\":%d}}",
      System.deviceID().c_str(), Time.now(), tempC, humidity, batteryV, WiFi.RSSI());

    Particle.publish("baron/telemetry", payload, PRIVATE);
    lastPub = millis();
  }
}
```

## 8) Next Step Input Needed

To move from planning to a working implementation, provide:

1. Particle product ID and whether the device is in a Product fleet.
2. Preferred stack (Node/React is default unless you want another stack).
3. Exact parameters/formulas to calculate.
4. Command catalog and safety constraints.
