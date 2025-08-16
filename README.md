Monitor System R
---esources Using Netdata

# Objective

Install Netdata and visualize system and app performance metrics in real-time.

# Tools

- **Netdata** (Free, open-source monitoring tool)
- **Docker**

---

# Mini Guide

### 1. Run Netdata via Docker

```bash
docker run -d --name=netdata -p 19999:19999 netdata/netdata

access to http://localhost:19999/
```
