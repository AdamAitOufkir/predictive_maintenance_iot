# Predictive maintenance for industrial equipment

This project simulates three industrial machines and follows their sensor readings through to a failure prediction and an alarm. It uses AI4I 2020 data for training and simulation.

## Features

- Simulate three sensors and publish telemetry over MQTT with QoS 1.
- Preprocess readings in Node-RED and request a failure probability from FastAPI.
- Store readings in InfluxDB, view them in Grafana, and stream predictions to a browser over WebSocket.
- Trigger a ThingsBoard alarm using a threshold that can be changed per machine without redeploying.
- Export the history over REST and compare MQTT, REST, and WebSocket with the same payload.

## Tech stack

| Role | Tools |
|---|---|
| Sensors and messaging | Python, Paho MQTT, Mosquitto |
| Processing | Node-RED and FastAPI |
| Model | scikit-learn, random forest, pandas, joblib |
| Storage and monitoring | InfluxDB, Grafana, ThingsBoard CE |
| Runtime | Docker Compose, Uvicorn, WebSocket |

## Three-layer architecture

```mermaid
flowchart TD
    subgraph sensors["1. Sensors"]
        csv["AI4I 2020 test data"]
        sim["Simulator · machines M1, M2, and M3"]
        csv --> sim
    end

    subgraph network["2. Network"]
        mqtt["Mosquitto · port 1883"]
    end

    subgraph application["3. Application and monitoring"]
        red["Node-RED · per-machine validation"]
        api["FastAPI · random forest prediction"]
        live["Live page · failure probability gauge"]
        influx["InfluxDB · time series"]
        grafana["Grafana · dashboard"]
        tb["ThingsBoard · shared threshold per machine"]
        alarm["CRITICAL alarm"]
        hist["CSV export · data/history.csv"]

        red -->|POST /predict| api
        api -->|Failure probability| red
        api -->|WebSocket /ws| live
        red -->|HTTP write| influx
        influx --> grafana
        red -->|MQTT gateway| tb
        tb -->|Probability above threshold| alarm
        tb -->|History via REST| hist
    end

    sim -->|MQTT QoS 1| mqtt
    mqtt -->|Machine telemetry| red
```

The Node-RED flow fans the broker telemetry out to three machine-specific preprocessing branches.

![Node-RED flow routing incoming MQTT telemetry to the machine branches and storage](docs/img/nodered_flux.png)

[View the machine preprocessing subflow](docs/img/nodered_sousflux.png).

## Why MQTT, REST, and WebSocket?

| | MQTT | REST / HTTP | WebSocket |
|---|---|---|---|
| Model | Publish and subscribe through a broker | Request and response | Persistent bidirectional connection |
| Who initiates? | Sensors publish; subscribers receive | Client | Either side can send messages |
| Reliability | QoS 1 uses broker acknowledgments for at-least-once delivery | HTTP status codes | TCP with no built-in application acknowledgment |
| Measured overhead | 26 bytes per message (12%) | 317 bytes per message (62%) | 21 bytes per message (10%) |
| Mean latency | 0.60 ms | 1.24 ms | 0.39 ms |
| Use in this project | Continuous sensor telemetry | Inference requests and ThingsBoard history | Push `panne_probable` to the live page |

The [benchmark](reports/benchmark.md) ran locally with 100 messages per protocol and the same 191-byte JSON payload. MQTT decouples the simulator from its consumers. REST fits one-off prediction and history requests. WebSocket lets the browser receive new predictions without polling.

## Setup and demo

You need Python 3.11 or later, Docker with Compose, approximately 4 GB of available RAM, and 5 GB of disk space. These commands use Bash on Linux or WSL. Run the stack on a demo machine because the services use local test settings.

### 1. Set up Python and train the model

```bash
git clone https://github.com/AdamAitOufkir/predictive_maintenance_iot.git
cd predictive_maintenance_iot
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ml.train
```

Training prepares `data/test.csv` and writes model artifacts to `ml/artifacts/`. The training script uses AI4I 2020. If the local dataset is missing and the download fails, it can generate synthetic data.

### 2. Start the platform

```bash
docker compose up -d
docker compose ps
```

ThingsBoard can take a few minutes to start the first time. Open a second terminal at the repository root on the same machine and run the inference API:

```bash
source .venv/bin/activate
uvicorn src.api:app --host 0.0.0.0 --port 8000
```

Node-RED runs in Docker and calls the API on the host. From the first terminal, check the API and provision the flows and devices:

```bash
curl http://localhost:8000/health
python scripts/setup_plateformes.py
```

The setup script creates the M1, M2, and M3 devices, the shared `threshold` attribute, the ThingsBoard alarm rule chain, and the Node-RED flow. See the [demo walkthrough](docs/05_deroulement_demo.md) and [cloud layer guide](docs/03_couche_cloud.md) for manual checks.

### 3. Simulate sensors and watch the results

```bash
python src/simulator.py --demo
```

Open the live page, the Grafana dashboard, and the ThingsBoard alarm view. The `--demo` flag deliberately increases the failure rate so alarms appear sooner. Change a machine’s shared `threshold` in ThingsBoard to test a different alarm threshold without restarting.

| Service | Local address | Use |
|---|---|---|
| Live page | http://localhost:8000 | Watch predictions over WebSocket |
| Grafana | http://localhost:3000 | Inspect telemetry in the “Projet 11” dashboard |
| ThingsBoard | http://localhost:8080 | Inspect devices and alarms or change their thresholds |
| Node-RED | http://localhost:1880 | Inspect the telemetry flow and inference call |
| InfluxDB | http://localhost:8086 | Query the time series |
| Mosquitto | `localhost:1883` | Receive MQTT telemetry |

**Live predictions.** The WebSocket page shows each machine’s probability and the alarm threshold.

![WebSocket dashboard with failure probabilities for three machines](docs/img/live_websocket.png)

**Telemetry history.** Grafana shows the measurements and model output stored in InfluxDB.

![Telemetry and failure probability in Grafana](docs/img/grafana_dashboard.png)

See the [ThingsBoard alarm example](docs/img/tb_alarmes.png) and [alarm rule chain](docs/img/tb_rule_chain.png).

The demo configuration is in [Docker Compose](docker-compose.yml), the [cloud guide](docs/03_couche_cloud.md), and the [setup script](scripts/setup_plateformes.py). Use credentials specific to your environment if you share an instance.

### 4. Reproduce the benchmark and export history

While the platform is running, open another terminal at the repository root and activate `.venv`:

```bash
python src/benchmark.py --n 100
python src/rest_history.py --hours 1
```

The benchmark writes to `reports/`, and the REST export writes to `data/history.csv`. Stop the simulator and API with Ctrl+C, then run `docker compose down` to stop the platform while keeping its volumes.

## Repository layout

```text
docker-compose.yml             Mosquitto, Node-RED, ThingsBoard, InfluxDB, Grafana
mosquitto/mosquitto.conf       MQTT broker configuration
grafana/provisioning/          InfluxDB data source and automatic dashboard loading
configs/
  nodered_flow.json            Flow and per-machine preprocessing subflow
  tb_rule_chain.json           ThingsBoard alarm rule chain export
  grafana_dashboard.json      Grafana dashboard definition
ml/
  features.py                  Shared training and inference transformations
  train.py                     Model training and evaluation
  train.ipynb                  Executed training walkthrough
  artifacts/                   Model, scaler, metrics, and confusion matrix
src/
  simulator.py                 Replay the test CSV over MQTT QoS 1
  api.py and live.html          REST inference and WebSocket live view
  rest_history.py              Export ThingsBoard history via REST
  benchmark.py                 Compare MQTT, REST, and WebSocket
scripts/setup_plateformes.py   Provision Node-RED and ThingsBoard
reports/benchmark.md           Protocol comparison
docs/                          Detailed descriptions of each layer
```

## Model results

The test set contains 2,000 rows with a 3.4% failure rate. These are the results from the [saved model evaluation](ml/artifacts/metrics.json).

| Threshold | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| 0.5 | 0.59 | 0.79 | 0.68 | 0.971 |
| 0.7 (alarm threshold) | 0.83 | 0.66 | 0.74 | 0.971 |

A higher threshold reduces false alarms and misses more failures. ThingsBoard stores the alarm threshold as a shared device attribute so it can be changed while the system is running.

[View the confusion matrix](ml/artifacts/confusion_matrix.png).

See [docs/](docs/) for the full walkthrough and [reports/benchmark.md](reports/benchmark.md) for the benchmark data.
