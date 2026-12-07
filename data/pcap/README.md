# Packet captures (pcap)

> **The raw captures are several gigabytes in total and are therefore hosted on Zenodo, not committed
> to this repository.**
>
> **Data archive (pcap):** https://doi.org/10.5281/zenodo.24926088 (DOI: `10.5281/zenodo.24926088`)

On Zenodo the captures are provided as **three archives, one per environment**: `real.zip`,
`gns3.zip`, `ns3.zip`. To reproduce the analysis, download them and extract each into the matching
subfolder here:

```text
pcap/
├── real/    # extract real.zip here — physical DPU testbed (1 master + 20 workers)
├── gns3/    # extract gns3.zip here — GNS3 emulation (1 attacker + 3 bots + 1 web server + 2 PCs)
└── ns3/     # extract ns3.zip here  — NS-3 simulation (1 attacker + 3 bots + 1 web server + 2 PCs)
```

Each archive contains five captures named `<env>_<class>_NN.pcap` (see the naming convention below).

## File-naming convention

Please name every capture so that the environment, the class, and the capture index are unambiguous:

```text
<env>_<class>_<NN>.pcap
```

- `<env>`  : `real` | `gns3` | `ns3`
- `<class>`: `benign` | `http` | `syn` | `tcp` | `udp`
- `<NN>`   : two-digit capture index (`01`, `02`, …) if a class has more than one capture

Examples:

```text
real/real_benign_01.pcap
real/real_syn_01.pcap
gns3/gns3_http_01.pcap
ns3/ns3_udp_01.pcap
```

If a capture is a single long trace per class, drop the index (`ns3_udp.pcap`).

## Notes

- The captures total several GB, so they live on the external archive above; this repository keeps
  only the folder layout, the naming convention, and the inventory. Do **not** commit the raw `.pcap`
  bytes here (a `.gitignore` rule blocks them by default).
- On the archive, keep **one capture per class per environment** consistent with how the paper's
  blocks were sampled, so the counts match the tables.
- Do **not** rewrite or anonymise the captures silently — if any field (e.g. MAC/IP) is scrubbed for
  release, record exactly what was changed in [`../README.md`](../README.md).

## Capture inventory (fill in)

| File | Environment | Class | Packets | Size | Notes |
|---|---|---|---|---|---|
| `real/real_benign_01.pcap` | real | benign | [ ] | [ ] | |
| `real/real_http_01.pcap`   | real | http   | [ ] | [ ] | |
| `real/real_syn_01.pcap`    | real | syn    | [ ] | [ ] | SYN flood |
| `real/real_tcp_01.pcap`    | real | tcp    | [ ] | [ ] | |
| `real/real_udp_01.pcap`    | real | udp    | [ ] | [ ] | |
| `gns3/gns3_benign_01.pcap` | gns3 | benign | [ ] | [ ] | |
| `gns3/gns3_http_01.pcap`   | gns3 | http   | [ ] | [ ] | |
| `gns3/gns3_syn_01.pcap`    | gns3 | syn    | [ ] | [ ] | |
| `gns3/gns3_tcp_01.pcap`    | gns3 | tcp    | [ ] | [ ] | |
| `gns3/gns3_udp_01.pcap`    | gns3 | udp    | [ ] | [ ] | |
| `ns3/ns3_benign_01.pcap`   | ns3  | benign | [ ] | [ ] | |
| `ns3/ns3_http_01.pcap`     | ns3  | http   | [ ] | [ ] | |
| `ns3/ns3_syn_01.pcap`      | ns3  | syn    | [ ] | [ ] | |
| `ns3/ns3_tcp_01.pcap`      | ns3  | tcp    | [ ] | [ ] | |
| `ns3/ns3_udp_01.pcap`      | ns3  | udp    | [ ] | [ ] | |
