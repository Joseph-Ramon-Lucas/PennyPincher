# This file is for archival purposes only.
## Inspect Docker Volume
```docker volume inspect pennypincher_pennypincher-postgres-data```

## Setting up a Docker DB Container Manually (Deprecated)
```
docker run --name pennypincher_db \
  -e POSTGRES_PASSWORD=/run/secrets/db-password \
  -e POSTGRES_USER=postgres \
  -p 5432:5432 \
  -v pennypincher-postgres-data:/var/lib/postgresql \
  -v ../pennypincherdb.sql:/docker-entrypoint-initdb.d/pennypincherdb.sql:ro \
  -d postgres:18
  ```
  
### Command explanation
- `--name` = Container Name
- `--e` = Environment Variable
- `POSTGRES_PASSWORD` = Password for psql in container
- `POSTGRES_USER` = User for psql in container
- `POSTGRES_DB` = Database name for psql in container
- `-p` = Connection Port range
- `-v` = Create a Docker volume
- `pennypincher-postgres-data` = The name of the Docker volume 
- `/var/lib/postgresql` = Location of which files inside the container will be copied into the Docker volume
- `-d` = Run container in detached mode so it doesn't block the terminal for commandline access
- `postgres:18` = Run this container with the postgres Docker image version 18

## Access PostgreSQL within a client
- Connect to the Docker container and run the psql command
```docker exec -it pennypincher_db psql -U postgres```
- Connect to the Penny Pincher Database
```\c penny_pincher_db```

### Exec Command explanation
- `exec` = execute a command on the running Docker container
- `-i` = Keep the terminal session interactive
- `-t` = Specifies to Linux that the type of connection is to a terminal interface (tty)
