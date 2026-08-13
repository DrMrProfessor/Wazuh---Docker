# Wazuh – SOC Homelab (Docker, Single Node)

## Purpose
This Wazuh deployment is used as a personal SOC-style lab to gain hands-on experience with:
- Host-based intrusion detection
- Log analysis and alerting
- Security monitoring workflows similar to a junior SOC analyst role

The lab is intended for learning, experimentation, and resume evidence — not production use.

---

## Host Environment
- OS: Ubuntu Server
- Deployment: Docker + Docker Compose
- Network access: Local + Remote (Cloudflare Tunnel)

---

## Architecture Overview
Single-node Wazuh stack deployed via Docker:

- Wazuh Manager
- Wazuh Indexer (OpenSearch)
- Wazuh Dashboard

All components run on the same host for simplicity.

User → Browser
→ Cloudflare Tunnel
→ Wazuh Dashboard
→ Wazuh Manager
→ Wazuh Indexer


---

## Deployment Model
- Official Wazuh Docker single-node configuration
- Containers managed via docker-compose
- Volumes used for persistent data (indexer + config)
- No external agents yet (host-only monitoring)

---

## Key Configuration Decisions
- **Docker-based deployment**  
  Chosen for portability, repeatability, and ease of teardown/rebuild.

- **Single-node architecture**  
  Keeps complexity low while still reflecting real SOC tooling.

- **SSL verification adjustments**  
  Dashboard configured with relaxed SSL verification to resolve local certificate trust issues during setup.

- **Remote access via Cloudflare Tunnel**  
  Avoids port forwarding and exposes no inbound firewall rules.

---

## Access
- Local Dashboard:  
  `https://<local-ip>:5601` (or mapped dashboard port)

- Remote Dashboard:  
  `http://wazuh.sidequesting.dev`

Access is restricted via Cloudflare and Wazuh authentication.

---

## Validation Checks
- Wazuh Dashboard loads successfully
- Alerts visible in the dashboard
- Indexer and manager containers running
- Docker volumes persist data across restarts

---

## Known Issues / Lessons Learned
- SSL certificate trust caused dashboard connection failures
- Docker credential helper issues during initial setup
- Dashboard config changes require container restart
- Single-node setup is resource-intensive on lower-end hardware

These issues were resolved through configuration changes and container restarts.

---

## Future Improvements

- Create alert scenarios (failed logins, file integrity changes)
- Forward alerts to external systems (email / webhook)
- Separate Wazuh into its own VM or Proxmox host
- Implement role-based access in dashboard
