# Softy Pinko Docker Project

A containerized web application project demonstrating the step-by-step evolution of a multi-service architecture using **Docker** and **Docker Compose**, ranging from a simple static server to a load-balanced, reverse-proxied microservices setup.

---

## Project Structure & Progression

This repository is divided into multiple tasks, showcasing how applications scale in complexity:

* **Task 1 & 2:** Setting up a static front-end server using Nginx inside a Docker container.
* **Task 3:** Adding a dynamic Python (Flask) back-end API server and connecting it with CORS.
* **Task 4:** Simplifying container management by introducing **Docker Compose** (`docker-compose.yml`) to orchestrate both front-end and back-end simultaneously.
* **Task 5:** Implementing an Nginx **Reverse Proxy Server** to route traffic cleanly (`/` to front-end, `/api` to back-end) and hide internal ports from direct external access.
* **Task 6:** Scaling the application **horizontally** by running multiple backend instances and utilizing Nginx for **Round-Robin Load Balancing**.

---

## Architecture Overview (Task 6)

```text
[ Web Browser ] 
       │ (Port 80)
       ▼
┌──────────────┐
│ Proxy Server │ (Nginx Reverse Proxy & Load Balancer)
└──────┬───────┘
       │
       ├──────► /     ──────► [ Front-End Container ] (Static Nginx)
       │
       └──────► /api  ──────► [ Back-End Container 1 ] (Flask API)
                            [ Back-End Container 2 ] (Flask API)
