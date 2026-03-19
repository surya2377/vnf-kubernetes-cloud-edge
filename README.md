# VNF Deployment on Kubernetes — Cloud vs Edge

**COMP5123M Cloud Computing Systems — Coursework 2**
**University of Leeds | March 2026**

## Overview

This project deploys Open5GS 5G core Virtual Network Functions (VNFs) on two Kubernetes environments and compares their performance:

| Environment | Tool | vCPU | RAM |
|-------------|------|------|-----|
| Cloud-like | Minikube v1.38.1 | 2 | 3.5 GB |
| Edge-like | K3s v1.34.5 | 1 | 2 GB |

## VNFs Deployed

- **UPF** (User Plane Function) — `ghcr.io/borjis131/upf:v2.7.6`
- **AMF** (Access & Mobility Management Function) — `ghcr.io/borjis131/amf:v2.7.6`

## Quick Start

### Prerequisites
- macOS with Docker Desktop running
- Homebrew installed
- Multipass installed

### 1. Cloud Environment (Minikube)
```bash
minikube start --driver=docker --cpus=2 --memory=3500mb --disk-size=15g --kubernetes-version=v1.28.0 --profile=cloud-vm
kubectl apply -f k8s/
kubectl -n open5gs get pods --watch
```

### 2. Edge Environment (K3s)
```bash
multipass launch 22.04 --name edge-vm --cpus 1 --memory 2G --disk 10G
multipass shell edge-vm
curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644 --disable traefik --disable servicelb
kubectl apply -f k8s/
```

### 3. Run Performance Tests
```bash
# Deploy iperf3 server
kubectl run iperf-server -n open5gs --image=networkstatic/iperf3 --restart=Never -- iperf3 -s

# Get server IP
IPERF_IP=$(kubectl -n open5gs get pod iperf-server -o jsonpath='{.status.podIP}')

# TCP test
kubectl run iperf-client -n open5gs --image=networkstatic/iperf3 --restart=Never -- iperf3 -c $IPERF_IP -t 30

# UDP test
kubectl run iperf-client-udp -n open5gs --image=networkstatic/iperf3 --restart=Never -- iperf3 -c $IPERF_IP -u -b 100M -t 30

# Ping test
kubectl run ping-test -n open5gs --image=busybox --restart=Never -- ping -c 50 $IPERF_IP

# Resource usage
kubectl top pods -n open5gs
```

## Results Summary

| Metric | Cloud (Minikube) | Edge (K3s) |
|--------|-----------------|------------|
| TCP Throughput | 125 Gbits/sec | 86.4 Gbits/sec |
| TCP Retransmits | 60 | 5 |
| UDP Jitter | 0.013 ms | 0.002 ms |
| UDP Packet Loss | 0.012% | 0.13% |
| Ping Avg Latency | 0.11 ms | 0.22 ms |
| UPF Memory | 42 MiB | 26 MiB |
| AMF Memory | 34 MiB | 16 MiB |

![Results](results/vnf_comparison.png)

## Key Findings

- Cloud delivers 45% higher TCP throughput due to double the CPU
- Edge shows lower UDP jitter (0.002 ms) — better for real-time traffic
- Both environments run VNFs in under 80 MiB RAM combined
- K3s installs in 30 seconds vs 5 minutes for Minikube
- Identical YAML manifests work on both environments without modification

## Troubleshooting

See [GenAI_troubleshooting.md](GenAI_troubleshooting.md) for a full log of 15 issues encountered and resolved during the experiment.
EOF
