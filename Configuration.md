# Configuration

## Setup Environment Variables for Non-localhost
To deploy the Sawtooth Next Directory to non-localhost, make a copy of `.env.example` in the root directory and call the name the file `.env`. Set the following .env variables to the IP address/host name hosting the Next Directory:
```
SERVER_HOST=10.0.0.1
DB_HOST=10.0.0.1
HOST=10.0.0.1
```