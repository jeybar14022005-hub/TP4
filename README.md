# TP4 — Application MERN avec Docker et Docker Compose

## Description

Application MERN (MongoDB, Express, React, Node.js) conteneurisée avec Docker
et orchestrée avec Docker Compose.

## Architecture

- **client** : application React (Vite) servie par `serve` sur le port 3000.
  Elle appelle l'API via http://localhost:9000/api/health
- **server** : API Express (Node.js) sur le port 9000, route GET /api/health
- **mongodb** : base de données MongoDB, accessible uniquement via le réseau interne
- Tous les conteneurs communiquent via le réseau bridge `mern-network`.
  Le serveur reçoit la variable MONGO_URI=mongodb://mongodb:27017/myapp

## Fichiers Docker

- `Server/Dockerfile` : image mern-server (node:lts-alpine, npm start, port 9000)
- `Client/Dockerfile` : image mern-client (build Vite puis `serve -s dist -l 3000`)
- `docker-compose.yml` : orchestration des 3 services

## Lancer le projet

1. Cloner le dépôt
2. `docker compose up --build`
3. Client : http://localhost:3000 — API : http://localhost:9000/api/health

## Arrêter le projet

`docker compose down`
