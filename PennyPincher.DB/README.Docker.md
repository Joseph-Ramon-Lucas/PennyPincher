# Internal DB Configuration Notes
Before starting, make sure to disable existing psql services that may be running on the host machine:
- On Windows: stop the PostgreSQL service in Services.msc.
- On Linux/macOS: sudo service postgresql stop or brew services stop postgresql depending on how you installed it.
- You want no Postgres listening on 5432 except what Docker will start.

## 1. Set up secrets with Docker Swarm
- Ensure your terminal is pointed to this directory
  - `cd ./PennyPincher.DB`
- Enable Docker swarm if not enabled
```docker swarm init```
- Ensure a dbpassword file is created
```touch dbpassword.conf```
- Open the dbpassword.conf file and enter your password for the psql db.
- Add this file to docker secrets 
```docker secret create db-password ./dbpassword.conf``

Next, Proceed to setting up the API in `PennyPincher/PennyPincher.API/PennyPincher/README.Docker.md`