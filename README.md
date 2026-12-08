<p align="center">
  <img src="docs/img/logo.png" alt="P4TG logo" width="200">
</p>

<h1 align="center">P4TG</h1>

<p align="center">
  Traffic generation for Ethernet/IP networks at up to 4 Tb/s, measured in the data plane of the Intel Tofino™ ASIC.
</p>

<div align="center">

  ![License](https://img.shields.io/badge/licence-Apache%202.0-blue)
  ![Language](https://img.shields.io/badge/lang-rust-darkred)
  ![Built with P4](https://img.shields.io/badge/built%20with-P4-orange)
  ![Version](https://img.shields.io/badge/v-2.8.5-yellow)
  [![Tests](https://github.com/uni-tue-kn/P4TG/actions/workflows/tests.yml/badge.svg)](https://github.com/uni-tue-kn/P4TG/actions/workflows/tests.yml)

</div>

<p align="center">
  <img src="docs/img/screenshots/dashboard.png" alt="Dashboard with sine and triangle traffic patterns on two 100 Gb/s ports" width="1100">
</p>

## Generate, Measure, Automate

- **Generate up to 1 Tb/s** on Tofino 1 and **4 Tb/s** on Tofino 2, on 400G ports or channelized down to 10G.
- **Shape traffic** with CBR, Mpps, Poisson, IMIX, and line-rate patterns such as sine, square, or flashcrowd.
- **Customize headers** from Ethernet and IPv4/IPv6 to VLAN, QinQ, MPLS, VxLAN, GTP-U, and SRv6.
- **Measure in the data plane**: rates, loss and reordering, RTT and IAT histograms with percentiles, frame types and sizes.
- **Automate** with the REST API, multi-test runs, RFC2544 profiles, PDF/JSON reports, and Python scripts.

<table>
  <tr>
    <td><img src="docs/img/screenshots/packet-loss.png" alt="Packet loss on a 40 Gb/s port overloaded by a sine traffic pattern"></td>
    <td><img src="docs/img/screenshots/rtt-histogram.png" alt="RTT histogram of 50 Gb/s traffic with p25, p50, p75, and p90 markers"></td>
  </tr>
  <tr>
    <td align="center"><strong>Packet loss and reordering</strong></td>
    <td align="center"><strong>RTT histograms and percentiles</strong></td>
  </tr>
  <tr>
    <td><img src="docs/img/screenshots/settings.png" alt="Streams with traffic patterns, VLAN, QinQ, and MPLS encapsulation, and the RX port mapping"></td>
    <td><img src="docs/img/screenshots/stream-settings.png" alt="Stream settings with QinQ tags and IPv4 addresses with randomization masks"></td>
  </tr>
  <tr>
    <td align="center"><strong>Streams, patterns, and encapsulation</strong></td>
    <td align="center"><strong>Stream headers and IP randomization</strong></td>
  </tr>
</table>

<details>
  <summary><strong>More screenshots</strong></summary>
  <br>
  <img src="docs/img/screenshots/ports.png" alt="Port configuration with 100G ports and a 4x10G breakout">
  <p align="center"><strong>Ports, breakout, FEC, auto-negotiation, and ARP</strong></p>
  <img src="docs/img/screenshots/dashboard-dark.png" alt="Dashboard in dark mode">
  <p align="center"><strong>Dark mode</strong></p>
</details>

_The dashboard shows sine and triangle patterns on a 100 Gb/s loopback. The packet-loss view shows a 40 Gb/s port overloaded by a sine pattern peaking at 70 Gb/s, and the RTT histogram shows 50 Gb/s of 1518-byte frames on a link with about 10 ms RTT._

[Installation](#installation) · [Configuration](#configuration) · [Test Automation](#test-automation) · [Update Guide](#update-guide) · [REST API](https://uni-tue-kn.github.io/P4TG/) · [Changelog](docs/CHANGELOG.md) · [Cite](#cite)

---

## Overview

**P4TG (P4-based Traffic Generator)** is a programmable traffic generator built on the **Intel Tofino™ ASIC**.  
It enables reproducible experiments with Ethernet/IP traffic at high data rates while providing precise in-data-plane measurements.  
P4TG combines a **P4 data plane program**, a **Rust-based control plane**, and a **React-based configuration GUI**.

<p align="center">
  <img src="docs/img/architecture.png" alt="P4TG architecture: manual testing uses the front end and test automation uses the REST API (port 8000) of the controller, both in a Docker image; the controller talks gRPC (port 50052) to the P4 data plane on the Tofino switch, which generates test traffic, sends it through the device under test, and measures it on return" width="900">
</p>

Related publications:
- [P4TG: 1 Tb/s Traffic Generation for Ethernet/IP Networks](https://ieeexplore.ieee.org/document/10048513) (v1.0.0)  
- [Enhancements to P4TG: Protocols, Performance, and Automation](https://publikationen.uni-tuebingen.de/xmlui/handle/10900/163776) (v2.3.2)
- [Enhancements to P4TG: Histogram-Based RTT Monitoring in the Data Plane](https://doi.org/10.14279/depositonce-24399) (v2.4.0)
- [High-Speed Generation of Periodic Traffic Patterns on P4TG for DDoS and Burst-Load Evaluation](https://ieeexplore.ieee.org/abstract/document/11603500) (v2.7.1)

### Traffic Generation
- **Tofino 1:** Up to **1 Tb/s** across 10 × 100 Gb/s ports, or 40 × 10/25 Gb/s
- **Tofino 2:** Up to **4 Tb/s** across 10 × 400 Gb/s ports, or 40 × 10/25/100 Gb/s, or 80 × 10/25/50 Gb/s in channelized mode

Generated packet headers can be fully customized, including:
- Ethernet
- IPv4 (full address randomization)
- IPv6 (address randomization of 48 LSB)
- MPLS (up to 15 LSEs)
- VLAN
- QinQ
- VxLAN
- SRv6 (up to 3 SIDs, Tofino2 only)

### Measurements

Traffic may be looped back (directly or through other equipment) to measure:
- TX/RX rates
- Packet loss
- Packet reordering
- Inter-arrival times (IATs)
- Round-trip times (RTTs)
- Frame types
- Frame sizes

directly in the data plane to ensure accurate results.

### Version Highlights

<p align="center">
  <img src="docs/img/timeline.png" alt="P4TG version timeline" width="800">
</p>

See the full [Changelog](./docs/CHANGELOG.md).

### Feature Status

| Feature                                       | Status         |
| --------------------------------------------- | -------------- |
| Statistics                                    | ✅ Available    |
| Tofino 1 & 2 support                          | ✅ Available    |
| Web frontend (React)                          | ✅ Available    |
| Rust backend                                  | ✅ Available    |
| Ethernet, IPv4, IPv6                          | ✅ Available    |
| VLAN, QinQ, MPLS, VxLAN, GTP-U, SRv6          | ✅ Available    |
| ARP replies                                   | ✅ Available    |
| Dark mode                                     | ✅ Available    |
| IAT+RTT histogram & percentiles               | ✅ Available    |
| Automated testing                             | ✅ Available    |
| Line rate traffic patterns (e.g., flashcrowd) | ✅ Available    |
| File reporting                                | ✅ Available    |
| RFC2544 Test profile                          | ✅ Available    |
| Localization                                  | ⚠️ Experimental |
| NDP                                           | ⏳ Planned      |
| NETCONF                                       | ⏳ Planned      |

## Installation

P4TG requires a fully set up bf-SDE with `$SDE` and `$SDE_INSTALL` environment variables set. These are the only mandatory settings used by `p4tg.sh`; `P4TG_DIR` is normally detected automatically from the script location.
A detailed installation guide for the Intel SDE and P4TG can be found [here](./docs/INSTALL.md).

### Quick Start

The provided `p4tg.sh` script automates the installation of the data and control plane on Debian- / Ubuntu-based systems, provided that the SDE is installed correctly.
Make sure that the environment variables `$SDE` and `$SDE_INSTALL` are set. Run with `sudo -E` to pass environment variables.
```bash
Usage: sudo -E ./p4tg.sh [--nightly|--stable] [install|update|start|stop|restart|status]
```
Clone P4TG into `/opt/P4TG` and simply run `sudo -E ./p4tg.sh install` (tested on Debian-based systems). Change the paths at the top of `p4tg.sh` if needed.

`--nightly` selects the `nightly` Git branch and Docker image; `--stable` selects the `main` branch and `latest` image. The SDE paths and selected channel are stored in `/etc/default/p4tg`, so later direct starts and systemd restarts use the same configuration.

The `install` command will:
- Compile the data plane and copy it in place.
- Pull the Docker image and optionally start P4TG after an interactive prompt.
- Install a `p4tg.sh` symlink in `/usr/local/bin`.
- Install or update `p4tg.service` in `/etc/systemd/system`. This service file can be used to autostart P4TG on boot.

The `start` command will:
- Load all required kernel modules to operate the Tofino.
- Start the data plane and wait for it to become ready.
- Start the control plane docker image.

The control plane docker image:
- Starts a REST-API server on port `P4TG_PORT` (default: `8000`) at `/api`  
- Serves the React GUI at `/`  
- Access GUI: `http://<tofino-controller-ip>:P4TG_PORT`
- Access API: `http://<tofino-controller-ip>:P4TG_PORT/api`

---

### Configuration
**Docker compose file** `Controller/docker-compose.yaml` 
- `SAMPLE=1` → IAT sampling mode (default: `0`, data plane measurement)
- `LOOPBACK=true` → enable loopback testing mode
- `P4TG_PORT=8000` → changes the controller port
- `NUM_PORTS=32` → set number of front panel ports of your device
- `BFSHELL_HOST=127.0.0.1` / `BFSHELL_PORT=9999` → changes the bf_switchd CLI used for hardware QSFP queries


**Config file:** `Controller/config.json`  
- Specify ports for traffic generation. Per default, front panel ports 1 - 10 are configured automatically.
- Configure MAC address for ARP replies, `channel_count`, and port settings. Port settings can further be changed during runtime through the API or the GUI.

Example:
```json
{
  "tg_ports": [
    {
      "port": 1,
      "mac": "00:d0:67:a2:a9:42",
      "speed": "BF_SPEED_100G"
    },    
    {
      "port": 2,
      "mac": "fa:a6:68:e0:3d:70",
      "channel_count": 4,
      "speed": "BF_SPEED_25G"
    },
    {
      "port": 4,
      "mac": "d6:67:75:a1:94:c3",
      "channel_count": 8,
      "speed": "BF_SPEED_50G"
    },
    {
      "port": 5,
      "mac": "e2:bd:1e:02:dc:b4",
      "channel_count": 2,
      "speed": "BF_SPEED_200G"
    },
    {
      "port": 3,
      "mac": "00:d0:67:a2:a9:42",
      "speed": "BF_SPEED_100G",
      "fec": "BF_FEC_TYP_NONE",
      "auto_negotiation": "PM_AN_FORCE_DISABLE"
    }
  ]
}
```

#### Configuration Options

| Option             | Valid Values                                                                                                            |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `mac`              | Any valid MAC address                                                                                                   |
| `speed`            | `BF_SPEED_10G` · `BF_SPEED_25G` · `BF_SPEED_40G` · `BF_SPEED_50G` · `BF_SPEED_100G` · `BF_SPEED_200G` · `BF_SPEED_400G` |
| `channel_count`    | `2` · `4` · `8`                                                                                                         |
| `auto_negotiation` | `PM_AN_DEFAULT` · `PM_AN_FORCE_ENABLE` · `PM_AN_FORCE_DISABLE`                                                          |
| `fec`              | `BF_FEC_TYP_NONE` · `BF_FEC_TYP_FC` · `BF_FEC_TYP_REED_SOLOMON`                                                         |
| `breakout_mode`    | Deprecated: `true` · `false`                                                                                            |

#### Channelization

`speed` is always the per-channel speed; without `channel_count` the port is configured as `1x<speed>`. A channel is addressed by the first lane it uses, so channel numbers are not contiguous in every mode. `channel_count: 2` splits the cage into two equally sized halves, which is the layout a breakout cable with two legs expects.

| `channel_count` | `speed`               | Channels              | Lanes per channel | Tofino 1 | Tofino 2 |
| --------------- | --------------------- | --------------------- | ----------------- | -------- | -------- |
| *(none)*        | `10G` · `25G`         | `0`                   | 1                 | ✓        | ✓        |
| *(none)*        | `50G`                 | `0`                   | 2                 | ✓        | ✓        |
| *(none)*        | `40G` · `100G`        | `0`                   | 4                 | ✓        | ✓        |
| *(none)*        | `200G`                | `0`                   | 4                 | —        | ✓        |
| *(none)*        | `400G`                | `0`                   | 8                 | —        | ✓        |
| `2`             | `10G` · `25G`         | `0,2` / `0,4`         | 1                 | ✓        | ✓        |
| `2`             | `50G`                 | `0,2` / `0,4`         | 2                 | ✓        | ✓        |
| `2`             | `40G` · `100G`        | `0,4`                 | 4                 | —        | ✓        |
| `2`             | `200G`                | `0,4`                 | 4                 | —        | ✓        |
| `4`             | `10G` · `25G`         | `0,1,2,3` / `0,2,4,6` | 1                 | ✓        | ✓        |
| `4`             | `50G` · `100G`        | `0,2,4,6`             | 2                 | —        | ✓        |
| `8`             | `10G` · `25G` · `50G` | `0`–`7`               | 1                 | —        | ✓        |

Channels are listed as `Tofino 1 / Tofino 2` where the two differ, because the cage is 4 lanes wide on Tofino 1 and 8 on Tofino 2. Each channel gets an equally sized slot of the cage, and lanes that the configured speed does not need stay inactive: `2x25G` on Tofino 2 uses lanes 0 and 4 and leaves the other six dark, and `4x25G` uses lanes 0, 2, 4, and 6.

`40G` is available in the `1x` and `2x` modes but not with `channel_count: 4`. It exists only as a 4-lane variant, and the SDE rejects the 2-lane form that a `4x` channel would need.

Within a configured `channel_count`, every supported speed uses the same channel layout. The GUI and `POST /api/ports` can therefore change each channel's speed independently at runtime, for example from `4x25G` to a mix of 25G and 100G channels. Changing `channel_count` still requires updating `config.json` and restarting the controller.

Notes:
- Runtime ARP/MAC changes are kept in controller memory and are reset to `config.json` values on controller restart.
- Hardware QSFP details are available from the Ports GUI or `GET /api/qsfp`. Add `?port=1&channel=0` to retrieve the detailed `module-show 1/0` view. The endpoint navigates `ucli -> bf_pltfm -> qsfp` through bf_switchd's TCP CLI and requires a BSP that provides those commands.
- Default/mandatory FEC rules:
  - `200G`, `400G`, `4x100G`, and `8x50G` require `BF_FEC_TYP_REED_SOLOMON`
  - every other combination defaults to `BF_FEC_TYP_NONE` and accepts any FEC its speed supports (`10G` and `40G` exclude RS, `100G` excludes FC)


#### 64-port Tofino
Each front panel port requires two recirculation ports. They are configured automatically.
However, on the 64-port Tofino devices, you may have to manually set internal TX/RX recirculation ports to match your device.
Below is an example:

```json
{
  "tg_ports": [
    {
      "port": 49,
      "mac": "fa:a6:68:e0:3d:70",
      "speed": "BF_SPEED_100G",
      "recirculation_ports": {
        "tx_port": 50,
        "rx_port": 51
      }
    }
  ]
}
```
This uses front panel port 49 as a port for traffic generation and port 50 and 51 for internal recirculation. Ensure that the recirculation ports support the same line rate as the TG port.

---

## Test Automation

Automation scripts in [p4tg_test_automation](p4tg_test_automation/):

- Python script for starting/stopping tests, fetching stats, and rendering plots
- Quick start:  
  ```bash
  python run.py --payload payloads/your_test.json
  ```
- Example payloads included

See [README](p4tg_test_automation/README.md) for details.

---

## Update Guide
Run `sudo -E p4tg.sh update`.

The update keeps the selected stable/nightly channel. In an interactive terminal it asks whether to restart a previously running stack (default: yes), or whether to start a previously stopped stack (default: no). Noninteractive updates automatically restart a running stack and leave a stopped stack stopped. Use `--nightly` or `--stable` to switch channels during the update.

### Manually
1. Rebuild the data plane as described [here](docs/INSTALL.md#data-plane).  
2. Update controller:  
   ```bash
   docker compose pull
   docker compose up -d
   ```
3. If GUI issues occur, **clear browser storage**.  

---

## Documentation

- REST-API docs: [P4TG API Docs](https://uni-tue-kn.github.io/P4TG/)  
- Or via controller: `/api/docs`

---

## Development

For development instructions, please see [here](./docs/DEVELOPMENT.md)

---

## Who's Using P4TG

<div align="center">
  <a href="#"><img src="docs/img/logos/airbus.png" alt="Airbus" height="80"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="#"><img src="docs/img/logos/bdbos.png" alt="BDBOS" height="80"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="#"><img src="docs/img/logos/bell.jpg" alt="Bell" height="80"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="#"><img src="docs/img/logos/belwue.png" alt="BelWü" height="80"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="#"><img src="docs/img/logos/eci.png" alt="ECI" height="80"/></a>

  ... and many more!

</div>

---

## Cite
If you use P4TG in any of your publications, please cite the following papers:
1. S. Lindner, Marco Häberle, and M. Menth: [P4TG: 1 Tb/s Traffic Generation for Ethernet/IP Networks](https://ieeexplore.ieee.org/abstract/document/10048513), in IEEE Access, vol. 11, p. 17525 – 17535, Feb. 2023, IEEE
2. F. Ihle, E. Zink, S. Lindner, and M. Menth: [Enhancements to P4TG: Protocols, Performance, and Automation](https://publikationen.uni-tuebingen.de/xmlui/bitstream/handle/10900/163776/4th_kuvs_fg_netsoft_11.pdf), in KuVS Workshop on Network Softwarization (KuVS NetSoft), online, Apr. 2025
3. F. Ihle, E. Zink, M. Menth: [Enhancements to P4TG: Histogram-Based RTT Monitoring in the Data Plane](https://doi.org/10.14279/depositonce-24399), in Workshop on Resilient Networks and Systems (ReNeSys), Sept. 2025, Ilmenau, Germany
4. F. Ihle, E. Zink, and M. Menth: [High-Speed Generation of Periodic Traffic Patterns on P4TG for DDoS and Burst-Load Evaluation](https://doi.org/10.1109/NetSoft70012.2026.11603500), in IEEE 12th International Conference on Network Softwarization (NetSoft), p. 55 – 63, Jun. 2026, Berlin, Germany

```tex
@article{LiHae23,
  title   = {{P4TG: 1 Tb/s Traffic Generation for Ethernet/IP Networks}},
  author  = {Steffen Lindner and Marco Häberle and Michael Menth},
  journal = {{IEEE Access}},
  year    = 2023,
  month   = feb,
  volume  = 11,
  pages   = {17525--17535}
}

@article{IhZi25,
  title  = {{Enhancements to P4TG: Protocols, Performance, and Automation}},
  author = {Fabian Ihle and Etienne Zink and Steffen Lindner and Michael Menth},
  journal = {{KuVS Workshop on Network Softwarization (KuVS NetSoft)}},
  year   = 2025,
  month  = apr
}

@article{IhZi25_2,
  title  = {{Enhancements to P4TG: Histogram-Based RTT Monitoring in the Data Plane}},
  author = {Fabian Ihle and Etienne Zink and Michael Menth},
  journal = {{Workshop on Resilient Networks and Systems (ReNeSys)}},
  year   = 2025,
  month  = sep
}

@inproceedings{IhZi26,
  author    = {Ihle, Fabian and Zink, Etienne and Menth, Michael},
  title     = {{High-Speed Generation of Periodic Traffic Patterns on P4TG for DDoS and Burst-Load Evaluation}},
  year      = 2026,
  booktitle = {IEEE 12th International Conference on Network Softwarization (NetSoft)},
  pages     = {55--63},
  month     = jun
}
```
