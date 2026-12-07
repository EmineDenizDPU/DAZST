# Sim-to-Real Gap in DDoS Detection: Multi-Environment Statistical Analysis and Robust DQN Evaluation

This repository accompanies the study:

> **Sim-to-Real Gap in DDoS Detection: Multi-Environment Statistical Analysis and Robust DQN Evaluation**
> Emine Deniz Öz and Soydan Serttaş.
> Computer Engineering Department, Faculty of Engineering, Kütahya Dumlupınar University, 43100 Kütahya, Türkiye.
> IEEE Access. DOI: [to be added on publication]

It provides the **raw packet captures (pcap)**, the **packet- and flow-level distribution-shift
analysis outputs**, and the **cross-environment detection results** used in the paper, so that the
distribution analysis, the figures, and the detection experiments can be reproduced.

The study collects the **same five traffic classes** — benign, HTTP flood, SYN flood, TCP flood,
and UDP flood — in **three environments** of increasing realism:

| Environment | Role | Platform |
|---|---|---|
| **NS-3** | Simulation (`sim`) | NS-3 discrete-event simulator |
| **GNS3** | Emulation (`emu`) | GNS3 with real router/host images |
| **Real** | Physical testbed (`real`) | DPU-based testbed, 1 master + 20 workers |

The paper quantifies how far these environments differ (packet- and flow-level statistics) and how
badly detectors trained in one environment transfer to another, and proposes **DAZST**, a
DQN-based detector that uses only **unlabelled target-environment statistics** to narrow the
simulation-to-real gap.

## Repository structure

```text
.
├── data/
│   └── pcap/
│       ├── real/        # physical testbed captures
│       ├── gns3/        # emulation captures
│       └── ns3/         # simulation captures
│
├── analysis/
│   ├── packet_level/    # packet-level distribution-shift outputs
│   ├── flow_level/      # flow-level distribution-shift outputs
│   └── results/         # cross-environment detection results
│
├── environments/        # NS-3 code, GNS3 topology/config, attack-traffic generation
│   ├── ns3/
│   └── gns3/
│
├── docs/
│   └── data_dictionary.md   # column-by-column description of every CSV
│
├── LICENSE
└── README.md
```

## What is provided

- **`data/pcap/`** — the raw captures for every environment and class. See
  [`data/pcap/README.md`](data/pcap/README.md) for the file-naming convention.
- **`analysis/`** — every CSV behind the distribution-shift tables, figures, and the detection
  results tables. See [`analysis/README.md`](analysis/README.md) and
  [`docs/data_dictionary.md`](docs/data_dictionary.md).
- **`environments/`** — the NS-3 simulation program, the GNS3 topology and router configuration, and
  the physical-testbed description. See [`environments/README.md`](environments/README.md).

## Data availability

The analysis outputs in `analysis/` are committed to this repository. The **raw packet captures are
several GB and are hosted on an external data archive** (Zenodo / IEEE DataPort / figshare):

> **pcap archive (Zenodo):** https://doi.org/10.5281/zenodo.24926088
> (DOI: `10.5281/zenodo.24926088`)

See [`data/pcap/README.md`](data/pcap/README.md) for the folder layout and naming convention to use
after download.

## How to reproduce

1. Download the captures from the pcap archive above and place them under `data/pcap/` following
   [`data/pcap/README.md`](data/pcap/README.md).
2. Run the feature-extraction and analysis pipeline (see [`analysis/README.md`](analysis/README.md)).
3. The analysis step reproduces every CSV in `analysis/`, which in turn feed the paper's tables and
   figures.

## Citation

If you use this repository, please cite the paper above. A `CITATION.cff` / BibTeX entry will be
added on acceptance.

## License

Distributed under the **GNU General Public License v3.0** (see [`LICENSE`](LICENSE)).
