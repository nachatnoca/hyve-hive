# Products and portfolio

Hyve lists its product areas and five services on [its website](https://www.hyvesolutions.com/products). Most hyperscale work is custom and not published, so the named products below show capability more than sales mix.

## Portfolio at a glance

| Area | Named products | What it is for |
|---|---|---|
| AI infrastructure | Orion, Apex MGX 6U | GPU servers and racks for training and inference |
| Compute | Axis 1U and 2U, plus host processor boards | General cloud and enterprise servers |
| Storage | Atlas 5U | Very dense hard-drive storage |
| Networking | NexLink switches, Rack & Roll | Data center switching and pre-built network racks |
| Edge and telco | MIL-SPEC 2U platform | Rugged edge AI and 5G |
| Circuit boards (PCBA) | Custom and standard boards | US-based SMT assembly, test and failure analysis |
| Rack scale | Open Rack v3 (ORv3) portfolio | Modular racks to open standards |

## Diagrams

Hyve's datasheet sizes: Apex 265 x 448 x 900 mm; Atlas 220 x 435 x 1,030 mm; NexLink 87 x 438 x 650 mm and 23 kg.

These are simplified drawings. Counts and sizes come from Hyve's datasheets where stated; layouts are illustrative and are not Hyve drawings.

### Racks

![Three rack types, front view](diagrams/racks.svg)

The 128 GPUs per rack that Hyve quotes equals 16 Orion systems of eight.

![Inside a liquid-cooled rack, rear view](diagrams/liquidrack.svg)

### AI servers

![Orion class: block diagram](diagrams/orionblock.svg)

Based on [NVIDIA's HGX Rubin NVL8](https://www.nvidia.com/en-us/data-center/hgx.md) and a [Supermicro system](https://www.cisco.com/site/us/en/solutions/global-partners/supermicro/nvidia-hgx-rubin-nvl8-ds.html) on the same platform.

![Orion class: inside a 2U tray](diagrams/oriontop.svg)

![Apex MGX 6U: block diagram](diagrams/apexblock.svg)

![Apex MGX 6U: mechanical outline](diagrams/apexmech.svg)

### Storage and networking

![Atlas 5U: 112 drives, top view](diagrams/atlas.svg)

![NexLink: a 2U switch, front and top](diagrams/nexfront.svg)

![NexLink: block diagram](diagrams/nexblock.svg)

## AI infrastructure

**Orion with NVIDIA HGX Rubin NVL8** ([March 2026](https://www.hyvesolutions.com/newsroom/media-alert-from-the-data-center-floor-to-the-gtc-stage))
- 2U, direct liquid-cooled, eight Rubin GPUs, up to 2.3 TB of HBM4 memory
- Up to 128 GPUs per rack; Hyve says liquid captures up to 98% of system heat

**Apex MGX 6U AI Server** ([datasheet](https://cdn.prod.website-files.com/697d7e6ffbb0348d6224a869/6ac44a5040ad965efd663253_HyveSolutions-Datasheets-6U-MGX-r0-100526-web.pdf))
- Air-cooled, eight GPU slots, two Intel Xeon 6 processors up to 350 W each
- Supports NVIDIA RTX Pro 6000, AMD Instinct MI350P or Intel GPUs
- Up to 32 DDR5 memory slots and 8 x 400G network ports

**Work with Astera Labs** ([November 2026](https://www.hyvesolutions.com/newsroom/hyve-astera-labs-rack-scale-ai-inference))
- Uses Astera's PCIe switching to link accelerators. Apex systems with this technology are planned for Q1 2027.

## Compute

**Axis with 6th Gen AMD EPYC ("Venice")** ([November 2026](https://www.hyvesolutions.com/newsroom/hyve-6th-gen-amd-epyc-processors))
- 1U and 2U systems using Hyve-designed processor modules on OCP's DC-MHS modular standard
- Published motherboards cover [Intel Xeon 6 and AMD Venice](https://www.hyvesolutions.com/datasheet), in one- and two-socket versions

## Storage

**Atlas** ([datasheet](https://cdn.prod.website-files.com/697d7e6ffbb0348d6224a869/6ac44a4b4974a9e6463e63a8_HyveSolutions-Datasheets-Atlas-r0-100526-web.pdf))
- 5U, 112 x 3.5-inch drives, one Intel Xeon 6 processor
- About 315 lb fully loaded, which matters for handling and shipping

## Networking

**NexLink AI switch** ([datasheet](https://cdn.prod.website-files.com/697d7e6ffbb0348d6224a869/6ac44a630120e360db1f014a_HyveSolutions-Datasheets-NexLink-NetworkSwitch-web.pdf))
- 2U, 64 ports of 800 Gigabit Ethernet, 51.2 Tbps, Broadcom Tomahawk 5
- Runs the open-source SONiC network operating system

**NexLink management switch:** 1U, combining out-of-band management and console access.

Hyve also offers switches on [NVIDIA, Broadcom and Marvell silicon](https://www.hyvesolutions.com/products-page/network-switches).

## Services

| Service | What it covers |
|---|---|
| [Rack integration](https://www.hyvesolutions.com/services/rack-integration) | Assembly, cabling, firmware, burn-in and test |
| Data center supply chain services | Sourcing, buffering and spares |
| On-site support (H.U.G.S.) | Deployment, repairs and returns |
| [Liquid cooling](https://www.hyvesolutions.com/services/liquid-cooling) | Direct liquid-cooled racks, shipped wet or dry |
| Custom solutions | Joint design with the customer |

## Where the mix is heading

- Management expects [more networking, general compute and storage wins](https://stockanalysis.com/stocks/snx/transcripts/629053-q2-2026/) than accelerated compute.
- Liquid-cooled networking racks for several customers are due in production in [the first half of FY27](https://s21.q4cdn.com/109490932/files/content_files/TD-SYNNEX-Corporation-Q3-2026-Earnings-Call-Sep-24-2026.pdf).
- Complex networking racks tend to earn slightly more than average, and AI servers slightly less.

## What this means on the factory floor

Heavier racks, liquid cooling, higher power and faster product changes all raise the bar for test capacity, leak control, power supply and technician skill. **This is my inference** from the products, not a Hyve statement.
