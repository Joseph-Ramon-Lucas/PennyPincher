# Project Setup Guide with Docker for Development
**NOTE**
- The Database and API will each require their own configuration and setup prior to running the central `compose.yaml` at the project root.
- Follow the `README.Docker.md` files in the following directories:
  1. `./PennyPincher.DB`
  2. `./PennyPincher.API/PennyPincher` 
- For simplicity and consistency, use a *POSIX compliant* shell such as Bash when following any installation scripts.

**Tools**
- Docker Desktop:
  - https://docs.docker.com/get-docker/desktop/
- Node v24 or greater
  - https://nodejs.org/en/download

## 2. Setting up the UI, API, and DB containers with Compose Watch
- Watch continuously monitors for changes
```docker compose watch```
- To just build & run the containers
```docker compose up --build```
The Web UI will be available at http://localhost:5173/.
The Swagger API page will be available at https://localhost:7181/swagger/index.html.

## 3. How to stop the containers with Compose
```docker compose stop```
- Alternatively pressing `Ctrl + C` while the terminal is running in *watch* mode will stop the running services

## 4. How to remove the associated volumes
- Optionally delete all data from the volume: 
```docker compose down -v```

