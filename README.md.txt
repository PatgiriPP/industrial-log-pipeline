# 🏭 Industrial Log ETL Pipeline

This project is a complete **ETL (Extract, Transform, Load)** pipeline designed to process industrial log files.

A simple web interface (`index.html`) allows a user to upload a raw `.txt` or `.zip` log file. The file content is sent to a **Node-RED** API endpoint, which parses each line, transforms it into structured JSON, and loads it into an **OpenSearch** database. The data can then be explored and visualized using **OpenSearch Dashboards**.

The entire backend stack is containerized with Docker for easy setup.

## 🏛️ Architecture


1.  **Extract (Web UI):** The user opens `index.html` in their browser. This page reads a `.txt` or `.zip` file and `POST`s the text content to Node-RED.
2.  **Transform (Node-RED):** The Node-RED server (at `http://localhost:1880`) receives the raw text from the `/upload-log` endpoint. It splits the text by line and uses a "Parse Log Line" function to convert log entries (like `[ALARM]` and `[COM]`) into structured JSON.
3.  **Load (OpenSearch):** Each JSON object is sent from Node-RED to the OpenSearch database (at `http://opensearch:9200`), where it's stored in the `log-parser-index`.
4.  **Visualize (Dashboards):** The user can access OpenSearch Dashboards (at `http://localhost:5601`) to query, filter, and visualize the processed log data.

## ✨ Features

* **Web-based Upload:** Simple `index.html` uploader with no backend required.
* **ZIP File Support:** Automatically extracts and reads the first `.txt` file from a `.zip` archive.
* **Asynchronous API:** The `/upload-log` endpoint immediately responds with `202 (Accepted)` so the client doesn't have to wait for processing.
* **Powerful Parsing:** The Node-RED function node uses regex to parse different log types (`ALARM`, `COM`, etc.) into a clean JSON format.
* **Fully Dockerized:** All backend services (OpenSearch, Dashboards, Node-RED) are managed by a single `docker-compose.yaml` file.

## 🚀 How to Run

### Prerequisites

* [Docker](https://www.docker.com/products/docker-desktop/) and Docker Compose
* A web browser
* Git (for cloning)

### 1. Clone the Repository

```bash
git clone [https://github.com/YourUsername/industrial-log-pipeline.git](https://github.com/YourUsername/industrial-log-pipeline.git)
cd industrial-log-pipeline
```

### 2. Create the Docker Network

This stack uses an external Docker network to communicate.

```bash
docker network create elogic
```

### 3. Start the Services

This command will start OpenSearch, OpenSearch Dashboards, and Node-RED in the background.

```bash
docker compose up -d
```

The services will be available at:
* **Node-RED (Editor):** `http://localhost:1880`
* **Node-RED (API):** `http://localhost:1880/upload-log`
* **OpenSearch DB (API):** `http://localhost:9200`
* **OpenSearch Dashboards:** `http://localhost:5601`

The Node-RED flow from `node-red-data/flows.json` will be loaded automatically.

## 💡 How to Use

### 1. Upload a Log File

1.  Open the `index.html` file in your browser (you can just double-click it).
2.  Click "Choose File" and select a `.txt` or `.zip` log file.
3.  Click "Upload and Process File".
4.  You should see a "Success!" message. Your data is now in OpenSearch.

### 2. View in OpenSearch Dashboards

You need to tell Dashboards where to find your data. **You only need to do this once.**

1.  Open OpenSearch Dashboards: **`http://localhost:5601`**
2.  Click the main menu (☰) > **Management** > **Stack Management**.
3.  On the left, click **Data Views**.
4.  Click the **Create data view** button.
5.  For the **Index pattern**, type `log-parser-index`.
6.  On the next step, for the **Timestamp field**, select `@timestamp`.
7.  Click **Create data view**.

### 3. Discover Your Data!

You're all set. Click the main menu (☰) > **Discover**. You will see all your parsed log data in a clean, searchable table.