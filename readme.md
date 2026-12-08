# RBMK Reactor Simulator & Anomaly Detection

A real-time simulator of an RBMK-1000 nuclear reactor, controlled and monitored from a Grafana dashboard, with an LSTM autoencoder that detects anomalous reactor behaviour. Built as a student project.

**Tech stack:** Python · FastAPI · Redis · InfluxDB Cloud · Grafana · Cloudflare Tunnel · PyTorch

<!-- Add a dashboard screenshot here: ![Dashboard](docs/dashboard.png) -->

> ⚠️ **Educational project.** The physics model is heavily simplified and calibrated by hand. It is not a scientific or engineering tool.

## Features

- **Reactor simulation** updated every second: control rods, xenon poisoning, positive void coefficient, thermal power, neutron flux, coolant temperatures and steam fraction.
- **Automatic power regulator** holding 3200 MW.
- **Operator controls in Grafana:** control rod insertion, coolant flow, inlet water temperature and the AZ-5 emergency shutdown.
- **Live dashboard** with all reactor parameters, stored in InfluxDB Cloud.
- **Anomaly detection** with an LSTM autoencoder trained on normal reactor operation.

## Architecture

```mermaid
flowchart LR
    subgraph Cloud
        G[Grafana<br/>dashboard + buttons]
        I[(InfluxDB Cloud)]
        CF[Cloudflare Tunnel]
    end
    subgraph Local machine
        A[FastAPI webhook]
        R[(Redis)]
        S[Reactor simulator]
        M[Anomaly detector]
    end
    G -->|operator commands| CF
    CF --> A
    A -->|commands| R
    R --> S
    S -->|reactor state| I
    G -->|queries| I
    I --> M
    M -->|anomaly score| I
```

The simulator writes the reactor state to InfluxDB Cloud, and Grafana displays it. Buttons on the dashboard send commands to a FastAPI webhook on the local machine through a Cloudflare Tunnel. Redis passes the commands to the simulation loop.

## Operator commands

| Command | Value | Effect |
|---|---|---|
| `rods_movement` | 0–211 | Sets control rod insertion |
| `water_flow` | m³/h | Sets coolant flow |
| `in_water_temp` | °C | Sets inlet water temperature |
| `az5` | any | Emergency shutdown: inserts all control rods |

## Anomaly detection

An LSTM autoencoder learns to reconstruct sliding windows of normal reactor data. Windows it cannot reconstruct well are flagged as anomalies, and the result is shown on the dashboard. Details: [model/README.md](model/README.md)

## Running locally

1. Create a `.env` file with your InfluxDB Cloud credentials (`URL`, `TOKEN`, `ORG`, `BUCKET`) and an API key (`X_API_KEY`).
2. Start Redis: `docker run -d -p 6379:6379 redis:7-alpine`
3. Install dependencies: `pip install -r requirements.txt`
4. Run the API and the simulator:
   ```bash
   python api.py
   python app.py
   ```
5. Import `rbmk-control-room.json` into Grafana and expose the API with a Cloudflare Tunnel.

## Project structure

```
.
├── api.py                          # FastAPI webhook for operator commands
├── app.py                          # Simulation main loop
├── schemas.py                      # Reactor model, regulators, AZ-5
├── database.py                     # InfluxDB read/write
├── redis_client.py                 # Redis connection
├── grafana/rbmk-control-room.json  # Grafana dashboard
└── model/                          # LSTM autoencoder: training and live inference
```

## Authors

| Author | Role |
|---|---|
| [@github-handle](https://github.com/github-handle) | [role] |
| [@github-handle](https://github.com/github-handle) | [role] |

## License

Apache License 2.0. See [LICENSE](LICENSE).