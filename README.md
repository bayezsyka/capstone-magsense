# Capstone MAGSENSE

MAGSENSE is an IoT capstone project for monitoring black soldier fly larva cultivation. It connects sensor telemetry and actuator status with computer-vision results and harvest-readiness estimates in a React dashboard.

## How it fits together

- [`iot-esp32/`](iot-esp32/) contains the firmware for sensor readings and actuator control.
- [`edge-pi-python/`](edge-pi-python/) receives MQTT telemetry, stores data locally in SQLite, and syncs it to the central service. The edge stack also includes a YOLO inference service for larval-stage detection.
- [`backend-express/`](backend-express/) serves the API and WebSocket updates backed by PostgreSQL. [`frontend-react/`](frontend-react/) displays readings, alerts, and predictions. The harvest prediction service lives in [`ml-panen/`](ml-panen/).

## Run with Docker Compose

```sh
cp .env.example .env
```

Set a local database password and a strong `JWT_SECRET` in `.env` before starting the stack. Keep the database settings consistent across the services, and do not commit the file.

```sh
docker compose --profile simulator up --build -d
```

The `simulator` profile enables mock telemetry without an ESP32. Open the dashboard at `http://localhost:3000` with the default port settings. To create the first local administrator, replace `<local-admin-email>` with your own address and run `docker compose exec backend node scripts/seed-admin.js <local-admin-email>`. The script displays the generated password once.

The stack is split between `docker-compose.central.yml` and `docker-compose.edge.yml`. Use `docker compose logs -f` to inspect startup or `docker compose down` to stop the stack.
