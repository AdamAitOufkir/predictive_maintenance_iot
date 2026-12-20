# Maintenance prédictive d’équipements industriels

Ce projet simule trois machines industrielles et suit leurs mesures jusqu’à une prédiction de panne et une alarme. Il s’appuie sur les données AI4I 2020 pour l’entraînement et la simulation.

## Fonctionnalités

- Simuler trois capteurs et publier leurs mesures en MQTT avec QoS 1.
- Prétraiter les mesures dans Node-RED et obtenir une probabilité de panne via FastAPI.
- Enregistrer les mesures dans InfluxDB, les visualiser dans Grafana et diffuser les prédictions par WebSocket.
- Déclencher une alarme dans ThingsBoard avec un seuil modifiable par machine, sans redéploiement.
- Exporter l’historique via REST et comparer MQTT, REST et WebSocket sur une charge identique.

## Stack technique

| Rôle | Outils |
|---|---|
| Capteurs et réseau | Python, Paho MQTT, Mosquitto |
| Traitement | Node-RED et FastAPI |
| Modèle | scikit-learn, Random Forest, pandas et joblib |
| Données et suivi | InfluxDB, Grafana, ThingsBoard CE |
| Exécution | Docker Compose, Uvicorn et WebSocket |

## Architecture en trois niveaux

```mermaid
flowchart TD
    subgraph capteurs["1. Capteurs"]
        csv["AI4I 2020 · données de test"]
        sim["Simulateur · machines M1, M2 et M3"]
        csv --> sim
    end

    subgraph reseau["2. Réseau"]
        mqtt["Mosquitto · port 1883"]
    end

    subgraph application["3. Application et suivi"]
        red["Node-RED · validation par machine"]
        api["FastAPI · prédiction Random Forest"]
        live["Page live · jauge de panne"]
        influx["InfluxDB · séries temporelles"]
        grafana["Grafana · tableau de bord"]
        tb["ThingsBoard · seuil partagé par machine"]
        alarm["Alarme CRITICAL"]
        hist["Export CSV · data/history.csv"]

        red -->|POST /predict| api
        api -->|Probabilité de panne| red
        api -->|WebSocket /ws| live
        red -->|Écriture HTTP| influx
        influx --> grafana
        red -->|MQTT passerelle| tb
        tb -->|Probabilité supérieure au seuil| alarm
        tb -->|Historique via REST| hist
    end

    sim -->|MQTT QoS 1| mqtt
    mqtt -->|Télémétrie des machines| red
```

**Un rôle par protocole** : MQTT pour le **flux** de mesures, REST pour le **batch** (historique de
ré-entraînement, appel du modèle), WebSocket pour le **push temps réel** vers le navigateur.

## Pourquoi MQTT, REST et WebSocket ?

| | **MQTT** | **REST / HTTP** | **WebSocket** |
|---|---|---|---|
| Modèle | publish / subscribe via un broker | requête / réponse | connexion persistante bidirectionnelle |
| Qui initie ? | le capteur publie, les abonnés reçoivent | toujours le client | les deux (le serveur peut **pousser**) |
| Fiabilité | QoS 0 / **1** / 2 (accusé PUBACK) | code HTTP (200, 4xx, 5xx) | TCP, pas d'accusé applicatif natif |
| Overhead mesuré* | **26 o** / message (12 %) | **317 o** / message (62 %) | **21 o** / message (10 %) |
| Latence moyenne* | 0,60 ms | 1,24 ms | 0,39 ms |
| Usage dans le projet | flux continu capteurs → plateforme | historique ThingsBoard, appel `/predict` | `panne_probable` → page live |

\* `python src/benchmark.py`, 100 messages par protocole, même payload JSON de 191 octets, en local.
Résultats complets : [reports/benchmark.md](reports/benchmark.md).

- **MQTT pour le flux** : en-tête minuscule (2 octets de base), découplage capteur/consommateurs
  (le simulateur ignore qui lit), QoS 1 garantit « au moins une fois » même si le réseau coupe.
- **REST pour le batch** : on a besoin d'une **réponse** à une **question** ponctuelle
  (« donne-moi l'historique des 24 h », « quelle est la probabilité ? »). HTTP est universel, sans état,
  facile à sécuriser et à mettre en cache. Son overhead (en-têtes texte) ne gêne pas pour des appels rares.
- **WebSocket pour l'affichage live** : un navigateur ne parle pas MQTT nativement ; faire du polling REST
  toutes les secondes gaspillerait ~500 o par requête même sans nouveauté. Avec WebSocket, la connexion
  reste ouverte et **le serveur pousse** chaque prédiction dès qu'elle existe.

## Installation et démonstration

Prérequis : Python 3.11 ou plus récent, Docker avec Compose, environ 4 Go de mémoire libre et 5 Go d’espace disque. Les commandes ci-dessous utilisent Bash sous Linux ou WSL. Lancez le projet sur une machine de démonstration, car les services utilisent une configuration locale de test.

### 1. Préparer Python et entraîner le modèle

```bash
git clone https://github.com/AdamAitOufkir/predictive_maintenance_iot.git
cd predictive_maintenance_iot
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ml.train
```

L’entraînement prépare `data/test.csv` et les fichiers de modèle dans `ml/artifacts/`. Le script utilise AI4I 2020 et peut générer des données synthétiques si le téléchargement échoue et que le jeu de données local manque.

### 2. Démarrer la plateforme

```bash
docker compose up -d
docker compose ps
```

ThingsBoard peut prendre quelques minutes au premier démarrage. Sur cette même machine, ouvrez un deuxième terminal à la racine du dépôt pour l’API :

```bash
source .venv/bin/activate
uvicorn src.api:app --host 0.0.0.0 --port 8000
```

Node-RED, dans Docker, appelle l’API de l’hôte. Depuis le premier terminal, vérifiez l’API puis configurez le flux et les appareils ThingsBoard :

```bash
curl http://localhost:8000/health
python scripts/setup_plateformes.py
```

Le script prépare les appareils M1, M2 et M3, l’attribut partagé `threshold`, la chaîne d’alarme et le flux Node-RED. Le [guide de démonstration](docs/05_deroulement_demo.md) et le [guide de la couche cloud](docs/03_couche_cloud.md) décrivent les étapes manuelles de vérification.

### 3. Lancer les capteurs et observer les résultats

```bash
python src/simulator.py --demo
```

Ouvrez la page live, le tableau de bord Grafana et les alarmes ThingsBoard. Le mode `--demo` augmente volontairement la fréquence des pannes pour rendre les alarmes visibles. Dans ThingsBoard, modifiez l’attribut partagé `threshold` d’une machine pour tester la règle sans redémarrer les services.

| Service | Adresse locale | Utilisation |
|---|---|---|
| Page live | http://localhost:8000 | Voir les prédictions diffusées par WebSocket |
| Grafana | http://localhost:3000 | Consulter la télémétrie dans le tableau de bord « Projet 11 » |
| ThingsBoard | http://localhost:8080 | Voir les appareils et les alarmes, et modifier leur seuil |
| Node-RED | http://localhost:1880 | Inspecter le trajet des mesures et l’appel au modèle |
| InfluxDB | http://localhost:8086 | Examiner les séries temporelles |
| Mosquitto | `localhost:1883` | Recevoir les mesures MQTT |

Les paramètres de démonstration sont renseignés dans [Docker Compose](docker-compose.yml), dans le [guide cloud](docs/03_couche_cloud.md) et dans le [script de configuration](scripts/setup_plateformes.py). Utilisez des identifiants propres à votre environnement si vous partagez l’instance.

### 4. Reproduire le benchmark et exporter l’historique

Pendant que la plateforme fonctionne, exécutez ces commandes dans un autre terminal à la racine après avoir activé `.venv` :

```bash
python src/benchmark.py --n 100
python src/rest_history.py --hours 1
```

Le benchmark écrit dans `reports/`. L’export REST écrit dans `data/history.csv`. Arrêtez le simulateur et l’API avec Ctrl+C, puis lancez `docker compose down` pour arrêter la plateforme tout en conservant ses volumes.

## Contenu du dépôt

```
docker-compose.yml          5 services : mosquitto, nodered, thingsboard, influxdb, grafana
mosquitto/mosquitto.conf    broker MQTT
grafana/provisioning/       datasource InfluxDB + chargement automatique du dashboard
configs/
  nodered_flow.json         flux + sous-flux Prétraitement_Machine (paramètre machine_id)
  tb_rule_chain.json        export de la rule chain d'alarme ThingsBoard
  grafana_dashboard.json    dashboard Grafana
ml/
  features.py               transformation commune entraînement / inférence
  train.py                  entraînement + évaluation (script)
  train.ipynb               même chose pas à pas, avec explications (notebook exécuté)
  artifacts/                model.joblib, scaler.joblib, metrics.json, confusion_matrix.png
src/
  simulator.py              CAPTEUR : rejeu du CSV en MQTT QoS 1
  api.py + live.html        modèle ML en REST + push WebSocket + page live
  rest_history.py           REST : historique ThingsBoard pour ré-entraîner
  benchmark.py              comparatif MQTT / REST / WebSocket
scripts/setup_plateformes.py  configuration automatique Node-RED + ThingsBoard
reports/benchmark.md        tableau comparatif des protocoles
docs/                       explications détaillées par couche
```

## Résultats

**Modèle** (jeu de test : 2 000 lignes, 3,4 % de pannes)

| Seuil | Précision | Rappel | F1 | ROC-AUC |
|---|---|---|---|---|
| 0,5 | 0,59 | **0,79** | 0,68 | **0,971** |
| 0,7 (seuil d'alarme) | **0,83** | 0,66 | 0,74 | 0,971 |

Le seuil est un compromis : plus haut, moins de fausses alertes mais plus de pannes ratées.
C'est pourquoi il est stocké dans un **attribut partagé ThingsBoard**, réglable à chaud.

## Captures de la démonstration
![Télémétrie et probabilité de panne dans Grafana](docs/img/grafana_dashboard.png)
[Page live WebSocket](docs/img/live_websocket.png) · [Flux Node-RED](docs/img/nodered_flux.png) · [Alarmes ThingsBoard](docs/img/tb_alarmes.png) · [Matrice de confusion](ml/artifacts/confusion_matrix.png)
Retrouvez les détails du modèle et de la démonstration dans [docs/](docs/).
