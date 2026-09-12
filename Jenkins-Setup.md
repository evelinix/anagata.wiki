# Jenkins Setup

## Server

- **URL**: https://jenkins.jmediatech.online (external) / http://10.19.11.88:8081 (internal)
- **OS**: Fedora 43 (Linux)
- **Jenkins**: 2.568.3
- **Java**: OpenJDK 21

## Windows Agent Setup

### Prerequisites

1. JDK 21 installed at `C:\Program Files\Java\jdk-21.0.12`
2. Agent directory at `D:\dev\etc\agents\jenkins`

### Files

| File | Purpose |
|------|---------|
| `agent.jar` | Jenkins agent JAR (v3355) |
| `connect.bat` | Manual connection script |
| `install-service.bat` | Install as Windows service (via NSSM) |
| `uninstall-service.bat` | Remove Windows service |

### Connect Manually

```batch
cd D:\dev\etc\agents\jenkins
connect.bat
```

### Install as Service

```batch
# Requires NSSM (scoop install nssm)
install-service.bat
```

### Connection Details

| Field | Value |
|-------|-------|
| Jenkins URL | `http://10.19.11.88:8081` |
| Agent Secret | `3e4b83b9afddf9f3a128beea2a3cd2d5badee8fd5360fb420d4453dce7d0e425` |
| TCP Port | `50000` |
| WorkDir | `D:\dev\etc\agents\jenkins\workspace` |

## Firewall

Port 50000 must be open on the server for agent JNLP connection:

```bash
sudo firewall-cmd --add-port=50000/tcp --permanent
sudo firewall-cmd --reload
```

## Troubleshooting

### Agent won't connect
- Verify port 50000 is open: `Test-NetConnection 10.19.11.88 -Port 50000`
- Check Java version: `java -version` (must be 21+)
- Check Jenkins logs for errors

### Build fails with "no matching files found"
- `frontend/dist/` must exist before `go vet`
- Pipeline builds frontend first, then runs lint

### GenericTrigger not found
- Trigger must be defined in pipeline script's `triggers {}` block
- First build registers the trigger in Jenkins config
