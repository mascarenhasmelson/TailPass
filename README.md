<p align="center">
  <img src="images/tailpass.png" alt="TailPass logo" width="450">
</p>

# TailPass

TailPass is a Tailscale-powered TCP port forwarding tool that bridges your VLANs, containers, and hosts simply and securely.

Use it to reach web servers, SSH sessions, databases, or any other TCP service across your network without complex configuration. Add your local or remote services, and TailPass starts a tunnel for each one so that traffic flows through Tailscale. You get a lightweight dashboard, an efficient backend, and access to your services from any device on your tailnet.

## Architecture

<p align="center">
  <img src="images/Architecture.svg" alt="TailPass architecture diagram" width="800">
</p>

TailPass consists of three components, all containerized and managed with Docker Compose:

- **Backend (Go):** handles API requests, authentication, port forwarding, and health checks
- **Frontend (Vue.js):** web interface for configuration and monitoring
- **Database (PostgreSQL):** stores service, user, and session data

## Screenshots

### Dashboard

![TailPass dashboard](images/Dashboard.png)

### Create and View Services

![Creating a service](images/Create.png)

![Viewing services](images/View.png)

## Getting Started

### Prerequisites

- A Linux host (the Compose file uses host networking)
- [Docker](https://docs.docker.com/get-docker/) with Docker Compose
- [Tailscale](https://tailscale.com/download) installed, running, and connected on the host
- Ports `8000`, `8082`, and `5432` free on the host

### 1. Clone the Repository

```bash
git clone https://github.com/mascarenhasmelson/TailPass.git
cd TailPass
```

### 2. Configure the Environment

Edit the `.env` file in the project root. These are the default values:

```env
POSTGRES_USER=admin
POSTGRES_PASSWORD=StrongPassword123
POSTGRES_DB=tunnel_services
POSTGRES_PORT=5432
VITE_API_URL=http://localhost:8082

# Authentication
JWT_SECRET=change-this-to-a-long-random-string-in-production
COOKIE_SECURE=false
```

| Variable            | Description |
|---------------------|-------------|
| `POSTGRES_USER`     | Database user |
| `POSTGRES_PASSWORD` | Database password. Change it before first run. |
| `POSTGRES_DB`       | Database name |
| `POSTGRES_PORT`     | Database port. The Compose file currently uses `5432` regardless of this value. |
| `VITE_API_URL`      | Backend URL as seen **from your browser**. To open the dashboard from another device, use the host's IP, for example `http://100.x.x.x:8082`. |
| `JWT_SECRET`        | Key used to sign login tokens. Replace the default with a random value, for example the output of `openssl rand -hex 32`. |
| `COOKIE_SECURE`     | Set to `true` only when TailPass is served over HTTPS. |

### 3. Build and Run the Containers

```bash
docker compose up --build
```

Add `-d` to run the containers in the background.

### 4. Access the Services

| Service  | Address                 | Description |
|----------|-------------------------|-------------|
| Frontend | `http://localhost:8000` | TailPass web interface |
| Backend  | `http://localhost:8082` | Go API server |
| Database | `localhost:5432`        | PostgreSQL, using the credentials in `.env` |

From another device, replace `localhost` with the host's IP address.

### 5. Create the Admin Account

On your first visit, TailPass asks you to create an admin account. Registration closes once this account exists.

- The username must be 3 to 64 characters long.
- The password must be at least 10 characters long and include an uppercase letter, a lowercase letter, a number, and a symbol.

## Usage

TailPass forwards TCP connections from a local address and port on the host to a target service on the same machine, in a container, or elsewhere on your LAN or VLAN.

To add a service, enter:

| Field       | Description |
|-------------|-------------|
| Service name | A label for the service |
| Local IP    | Address TailPass listens on. Defaults to the host's Tailscale IP. |
| Local port  | Port TailPass listens on. Leave blank to get a random free port. |
| Remote IP   | IP address of the target service |
| Remote port | Port of the target service |

The local IP controls who can reach the forwarded port:

- `127.0.0.1`: only the host itself
- `100.x.x.x` (Tailscale IP): devices on your tailnet
- `0.0.0.0`: all network interfaces

For example, to reach SSH on `192.168.1.10:22`, set it as the remote address and choose local port `2222`. Then connect from any device on your tailnet:

```bash
ssh -p 2222 user@100.x.x.x
```

Saved tunnels are restored automatically when the backend restarts.

## Security Notes

- Change `POSTGRES_PASSWORD` and `JWT_SECRET` before running TailPass. The defaults are public.
- With host networking, ports `8000`, `8082`, and `5432` may be reachable on all interfaces. Restrict them with a firewall.
- Binding a service to `0.0.0.0` exposes it to every network the host is connected to.

## License

Released under the [MIT License](LICENSE).
