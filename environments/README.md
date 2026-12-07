# Experimental environments

The same five traffic classes — benign, HTTP flood, SYN flood, TCP flood, UDP flood — were collected
in three environments of increasing realism. The NS-3 simulation program and the GNS3 topology and
router configuration are included in this folder:

```text
environments/
├── ns3/
│   └── ns3_simulation.cc                     # NS-3 simulation program
└── gns3/
    ├── topology/GNS3_Network_Topology.gns3   # GNS3 project file (open in GNS3)
    └── network-config/GNS3-Network-Configuration.md   # router / VPCS / gateway configuration
```

## 1. NS-3 — simulation (`sim`)

- Discrete-event simulation in **NS-3** (version [NS-3 VERSION — see the paper]).
- Topology: 1 attacker + 3 bots + 1 web server + 2 PCs.
- Simulation program: [`ns3/ns3_simulation.cc`](ns3/ns3_simulation.cc). Build it inside an NS-3
  source tree (`scratch/`) and run with NS-3's `./ns3 run`. Traffic is produced entirely inside the
  simulator and captured per class.

## 2. GNS3 — emulation (`emu`)

Emulation in **GNS3** (version 2.2.53) with real router/host images. Two networks joined by
configured routers:

- **Bot network:** `192.168.10.0/24` — attacker and the three bots.
- **Server network:** `22.22.22.0/24` — target web server.
- Routers run **RIP v2**; VPCS devices and a Cloud object bridge the GNS3 networks to the VMware
  VMnet interfaces.

Reproduce it by opening [`gns3/topology/GNS3_Network_Topology.gns3`](gns3/topology/GNS3_Network_Topology.gns3)
in GNS3 and applying the router, VPCS, gateway, and route commands in
[`gns3/network-config/GNS3-Network-Configuration.md`](gns3/network-config/GNS3-Network-Configuration.md).

## 3. Real — physical testbed (`real`)

The most realistic environment is a **physical DPU-based testbed** on real hardware: 1 master node +
20 worker nodes, running the same five traffic classes as NS-3 and GNS3. The DDoS traffic is
generated from the attacker/bot hosts toward the web-server target and captured per class.

## Attack-traffic classes

| Class | Description |
|---|---|
| `benign` | Normal background traffic |
| `http` | HTTP flood |
| `syn` | TCP SYN flood |
| `tcp` | TCP flood |
| `udp` | UDP flood |

## Feature extraction

- **Packet level:** five features read directly from the IPv4/transport headers — packet length,
  log10 inter-arrival time (floor 5e-7 s), TTL, TCP flags (0 for non-TCP), and protocol.
- **Flow level:** bidirectional 5-tuple flows (15 s idle / 120 s active timeout, ≥ 2 packets),
  22 features; flag features are per-flow 0/1 presence indicators.
