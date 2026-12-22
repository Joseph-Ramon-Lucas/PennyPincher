# 1. Set up secrets with Docker Swarm
- Ensure your terminal is pointed to this directory
  - `cd ./PennyPincher.API/PennyPincher`
- Ensure a `dbConnectionString.secret.conf` file is created:
    - ```touch dbConnectionString.secret.conf```
- Open the `dbConnectionString.secret.conf` file and enter your password for the psql db in the following format:
    - ```hostname:port:database:username:password```
    - For example: `db:5432:penny_pincher_db:postgres:YOUR_PASSWORD_HERE`
    - *Compose mounts this file as `/run/secrets/db-conn-str`*

  
# 2. Create an HTTPS dev TLS certificate for the API
1. Create a local directory to store the cert (using BASH or similar POSIX shell)
    - `mkdir -p "$HOME/.aspnet/https"`
2. Create TLS dev-cert
    - create a password for the cert
    - `dotnet dev-certs https -ep "$HOME/.aspnet/https/pennypincher-api.pfx" -p "YOUR_PASSWORD_HERE"`
3. Add your password to an .env file:
    - Ensure `.env` is created at `PennyPincher.API/PennyPincher/.env`:
        - From the repository root, run `touch PennyPincher.API/PennyPincher/.env`
    - Add your TLS certificate password to the `.env` file using the ASP.NET Core configuration key:
        - `ASPNETCORE_Kestrel__Certificates__Default__Password=YOUR_PASSWORD_HERE`
  
  
### References
* [Docker's .NET guide](https://docs.docker.com/language/dotnet/)
* The [dotnet-docker](https://github.com/dotnet/dotnet-docker/tree/main/samples)
  repository has many relevant samples and docs.