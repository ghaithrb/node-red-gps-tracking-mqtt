# Real-Time GPS Tracking with MQTT and Node-RED

A Node-RED demo that simulates a moving GPS device, receives its positions over MQTT, displays the live position on a map, records a trip, and reports when the device crosses a configurable geofence.

## Screenshots

The screenshots below show the dashboard with the simulated object inside and outside the geofence. The README copies have browser chrome and coordinate readouts removed.

| Inside the geofence | Outside the geofence |
|---|---|
| ![Tracking dashboard with the object inside the geofence](img/readme/dashboard-in-zone.png) | ![Tracking dashboard with the object outside the geofence](img/readme/dashboard-out-of-zone.png) |

## Features

- Simulated GPS positions published as JSON to `tracking/gps` every 2 seconds.
- Validation of latitude and longitude before processing.
- Live map marker colored green inside the zone and red outside it.
- Adjustable circular geofence, with alerts published to `tracking/alert` when the object enters or exits.
- Position history appended to `trajets_gps.jsonl` and a dashboard control to draw or clear the route.
- Dashboard with speed gauge, position and zone status, speed chart, map, and history controls.

## Architecture

```mermaid
flowchart LR
    SIM["GPS simulator"] -- "tracking/gps" --> MQTT(("Local Mosquitto broker"))
    MQTT -- "tracking/gps" --> NR["Node-RED: validate, geofence, history"]
    NR --> MAP["Worldmap"]
    NR --> DASH["Dashboard"]
    NR --> HIST[("trajets_gps.jsonl")]
    NR -- "tracking/alert" --> MQTT
```

## Requirements

- Node.js and Node-RED
- Eclipse Mosquitto, running locally on port `1883`
- Node-RED palettes: `node-red-dashboard` and `node-red-contrib-web-worldmap`
- Internet access for map tiles

## Setup

1. Install and start Mosquitto. Its default local listener is sufficient for this demo.
2. Install Node-RED and start it with `node-red`.
3. In the Node-RED user directory, install the required palettes and restart Node-RED:

   ```sh
   npm install node-red-dashboard node-red-contrib-web-worldmap
   ```

4. In the Node-RED editor, import [`flows_tracking_gps.json`](flows_tracking_gps.json) and select **Deploy**.
5. Open the dashboard at <http://localhost:1880/ui>. The map is also available at <http://localhost:1880/worldmap/>.

The simulator starts shortly after deployment. It follows a loop of demo waypoints in Paris. To use a real device, publish JSON with numeric `lat` and `lon` fields to `tracking/gps`; `speed` is optional and expressed in km/h.

## MQTT messages

| Topic | Direction | Example payload |
|---|---|---|
| `tracking/gps` | Device or simulator → Node-RED | `{"lat":48.8566,"lon":2.3522,"speed":12.3}` |
| `tracking/alert` | Node-RED → subscribers | `{"alerte":"sortie_zone","lat":48.8584,"lon":2.2945,"ts":1795953600000}` |

The alert field is `sortie_zone` when leaving the zone and `entree_zone` when returning. `ts` is a Unix timestamp in milliseconds.

## Manual checks

Subscribe to project messages:

```sh
mosquitto_sub -t 'tracking/#' -v
```

Send a sample position:

```sh
mosquitto_pub -t tracking/gps -m '{"lat":48.8584,"lon":2.2945,"speed":40}'
```

Send an invalid latitude to confirm validation:

```sh
mosquitto_pub -t tracking/gps -m '{"lat":200,"lon":1}'
```

For a stable manual check, disable the **Tick 2 s** inject node and deploy before publishing test messages; otherwise the simulator continues publishing.

## Configuration

- **Broker:** edit the shared Mosquitto broker configuration in the flow.
- **Topics:** edit the MQTT input/output nodes.
- **Route and simulation speed:** edit the **Simulation du trajet** function and **Tick 2 s** inject node.
- **Geofence centre:** edit the coordinates in both **Définir la zone** and **Valider + enrichir** functions.
- **Geofence radius:** use the dashboard control; the startup value is 3000 metres.
- **History file:** the flow reads and writes `trajets_gps.jsonl` relative to the directory where Node-RED was started.

## Troubleshooting

| Symptom | Check |
|---|---|
| MQTT nodes are disconnected | Make sure Mosquitto is running locally on port `1883`. |
| Marker does not move | Confirm **Tick 2 s** is enabled and the flow has been deployed. |
| `/ui` is not found | Install `node-red-dashboard` and restart Node-RED. |
| Map is blank | Install `node-red-contrib-web-worldmap` and check internet access for map tiles. |
| History cannot be displayed | Let positions accumulate first; the history file is created at runtime. |

## Project files

- [`flows_tracking_gps.json`](flows_tracking_gps.json) — importable Node-RED flow.
- [`img/readme/`](img/readme/) — sanitized screenshots intended for the public README. Other local images and captured history are excluded from Git.
- [`.gitignore`](.gitignore) — excludes local data and files that should not be committed.

The Node-RED flow uses a local broker and contains no broker credentials. Avoid publishing local reports, runtime history, recordings, installers, or screenshots that expose browser session identifiers or private coordinates.
