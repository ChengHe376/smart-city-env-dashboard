# Smart City Environmental Monitoring & Analysis Dashboard

This project implements a **Smart City environmental monitoring system** using **Node-RED** and **MongoDB**, integrating public environmental and weather data sources to support real-time visualization and correlation analysis.

The system is fully containerized with Docker and designed to be **reproducible, extensible, and suitable for internship project demonstration**.

---

## Project Overview

The system ingests and processes multiple urban environmental data streams, including:

- Air Quality Health Index (AQHI)
- Weather data from the Hong Kong Observatory (temperature, humidity, rainfall)
- Wind speed and gust data (CSV-based)

Processed data is stored in MongoDB and visualized via Node-RED dashboards.  
Correlation analysis (e.g., Pearson correlation) is applied to study relationships between air quality and meteorological factors.

---

## System Architecture

- **Data Ingestion**: Public APIs and CSV sources
- **Processing Layer**: Node-RED flow logic
- **Storage**: MongoDB
- **Visualization**: Node-RED Dashboard
- **Deployment**: Docker containers

---

## Project Structure

```text
.
├── flows/
│   └── flows_final.json          # Node-RED flow export
├── reproduction/
│   └── reproduction_steps.md     # Step-by-step reproduction guide
├── docker/
│   └── docker_id.txt             # Local runtime verification (optional)
├── README.md
└── .gitignore
```

---

## Docker Images

The project uses the following official Docker images:

- **Node-RED**: `nodered/node-red:latest`
- **MongoDB**: `mongo:latest`

No custom images are required.

---

## Reproduction Guide (Quick Start)

### 1. Create a Docker network

```bash
docker network create smart-city-net
```

### 2. Start MongoDB

```bash
docker run -d --name Mymongo --network smart-city-net   -p 27017:27017   -e MONGO_INITDB_ROOT_USERNAME=admin   -e MONGO_INITDB_ROOT_PASSWORD=<YOUR_PASSWORD>   mongo:latest
```

### 3. Start Node-RED

```bash
docker run -d --name nodered --network smart-city-net   -p 1880:1880   -v ./node_red_data:/data   nodered/node-red:latest
```

### 4. Import Node-RED Flow

1. Open `http://localhost:1880`
2. Import `flows/flows_final.json`
3. Configure MongoDB credentials **manually in the Node-RED UI**
4. Deploy the flow

---

## Security & Configuration Notes

- **No credentials are stored in this repository**
- All passwords are replaced with placeholders such as `<YOUR_PASSWORD>`
- MongoDB credentials must be configured locally during deployment
- Public data APIs used in this project do not require authentication

---

## Results & Features

- Real-time AQHI and weather visualization
- Wind speed and gust trend analysis
- Pearson correlation analysis between AQHI and meteorological variables
- MongoDB-backed historical data storage
- Modular Node-RED flow design for easy extension

---

## License

For academic and educational use.
