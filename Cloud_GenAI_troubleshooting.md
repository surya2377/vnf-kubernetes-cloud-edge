# GenAI Troubleshooting Log

Tool used: Claude (Anthropic)

---

## Issues and Solutions

| # | Problem | Solution | Worked? |
|---|---------|----------|---------|
| 1 | `minikube start` stuck at `quote>` prompt | Ran as a single-line command | ✅ Yes |
| 2 | Docker daemon not running | Ran `open -a Docker` to launch Docker Desktop | ✅ Yes |
| 3 | `ErrImagePull` for `gradiant/open5gs:2.6.6` | Tried `gradiant/open5gs:latest` | ❌ No |
| 4 | `ErrImagePull` for `gradiant/open5gs:latest` | Tried `openverso/open5gs:2.7.2` | ❌ No |
| 5 | `ErrImagePull` for `openverso/open5gs:2.7.2` | Switched to `ghcr.io/borjis131/upf:v2.7.6` and `ghcr.io/borjis131/amf:v2.7.6` | ✅ Yes |
| 6 | `sed` did not update YAML files | Deleted and recreated files using `rm` + `cat >` | ✅ Yes |
| 7 | `CrashLoopBackOff` — cannot open log file | Added `initContainer` to create log directory + `emptyDir` volume | ✅ Yes |
| 8 | `iptables: Permission denied` in UPF pod | Added `securityContext: privileged: true` | ✅ Yes |
| 9 | `ping` not found in container | Used `kubectl get pods -o wide` to confirm pod IPs instead | ✅ Yes |
| 10 | `kubectl top pods` — Metrics API not available | Ran `minikube addons enable metrics-server` | ✅ Yes |
| 11 | iperf3 gave unrealistic 101 Gbits/sec | Client was testing loopback — deployed separate client pod targeting server pod IP | ✅ Yes |
| 12 | `traffic-gen` pod crashed | Switched to `busybox` image with `sleep 3600` | ✅ Yes |
| 13 | `multipass transfer` ran inside edge VM | Moved to correct Mac terminal tab | ✅ Yes |

---
