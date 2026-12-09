# Transparent TLS Interception Proxy

A Linux-based transparent TLS proxy built as a B.Tech Project (BTP) for intercepting and inspecting encrypted TCP traffic (HTTPS, SMTPS) without requiring explicit client-side proxy configuration.

## Architecture

```text
  Client Machine                     Transparent TLS Proxy (Linux)                     Upstream Server
 ┌──────────────┐      iptables       ┌──────────────────────────┐                    ┌───────────────┐
 │  HTTPS/SMTPS │ ─── PREROUTING ───► │ main.py (ports 443,      │ ─── TLS Client ──► │ Original Dest │
 │    Client    │      REDIRECT       │   465, 587)              │                    │  (from        │
 └──────────────┘                     │  ├─ utils/conntrack.py   │                    │   conntrack)  │
        ▲                             │  ├─ utils/certificate.py │                    └───────────────┘
        │                             │  └─ Connectors/          │
        │  GET /certificate           │     client & server mgrs │
        └─────────────────────────────┤ server.py (Flask CA dist)│
           (SHA-256 verified)         └──────────────────────────┘
```

### How It Works
1. **Traffic Redirection (`start-proxy.sh`):** Configures an `iptables` NAT `PREROUTING` `REDIRECT` rule so TCP traffic routed through the proxy host is transparently intercepted on ports `443` (HTTPS), `465`, and `587` (SMTPS).
2. **Original Destination Lookup (`utils/conntrack.py`):** Queries Linux Netfilter connection tracking (`conntrack -L`) using the client's source IP and port to recover the original destination IP before NAT redirection.
3. **Dynamic X.509 Certificate Generation (`utils/certificate.py`):** Mints per-domain 2048-bit RSA certificates on the fly (with SAN, `KeyUsage`, and `SERVER_AUTH` `ExtendedKeyUsage`) signed by a local Root CA.
4. **Dual-Side TLS Bridging (`Connectors/`):** `ClientSocketManager` terminates the client-facing TLS session using the generated certificate, while `ServerSocketManager` establishes an upstream TLS session to the real destination and relays traffic bidirectionally.
5. **Root CA Distribution (`server.py` & `utility_shell_scripts/`):** A Flask service exposes `/certificate` with SHA-256 hash checking so client hosts can fetch and install the Root CA into their system trust store (`establish_system_root_ca.sh`).

## Repository Layout

- `main.py` — Multithreaded TCP listener spawning client/server socket managers per connection.
- `Connectors/client_socket_manager.py` — Client-facing TLS termination and forwarding.
- `Connectors/server_socket_manager.py` — Upstream TLS connection management.
- `utils/conntrack.py` — Original destination IP extraction via `conntrack`.
- `utils/certificate.py` — Dynamic X.509 leaf certificate generation signed by the local Root CA.
- `server.py` — Flask server for distributing `issuer-ca.crt` with SHA-256 verification.
- `start-proxy.sh` — Installs the `iptables` NAT redirect rule and launches `main.py`.
- `utility_shell_scripts/` — Helper scripts for gateway routing, Root CA installation, VM, and container setup.

## Prerequisites

- Linux host with `iptables`, `conntrack`, and `agrep` installed (`sudo` privileges required for Netfilter rules and `conntrack -L`).
- Python 3.8+ with `cryptography` and `flask`:
  ```bash
  pip install cryptography flask
  ```

## Setup & Usage

1. **Generate a local Root CA (do not commit private keys):**
   ```bash
   mkdir -p certs
   openssl req -x509 -newkey rsa:2048 -nodes \
     -keyout issuer-ca.key -out issuer-ca.crt \
     -days 365 -subj "/CN=Local TLS Proxy Root CA"
   ```

2. **Start the Root CA distribution server (optional, for client provisioning):**
   ```bash
   python3 server.py
   ```
   On client machines, install the Root CA into the system trust store using `utility_shell_scripts/establish_system_root_ca.sh`.

3. **Start the transparent proxy:**
   ```bash
   chmod +x start-proxy.sh
   ./start-proxy.sh
   ```

## Security Notice

This project is intended strictly for educational, research, and authorized network-security testing environments. Never deploy a TLS interception proxy without explicit authorization, and keep `issuer-ca.key` strictly local and protected.
