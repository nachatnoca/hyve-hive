# Manufacturing enablement

Manufacturing enablement means getting a product ready to be built well, quickly and repeatedly. This section links Hyve's products to the problems a factory has to solve.

Most of it is **general engineering practice**. Hyve does not publish its yields, board sizes or process limits. Numbers from a [board maker's blog](https://www.nextpcb.com/blog/gpu-board-assembly-manufacturing) and an [industry article](https://www.allaboutcircuits.com/industry-articles/how-soc-integration-impacts-smt-assembly-yield/) are **reported** and show typical scale only.

## DFx: design for what comes next

![DFx: designing for everything that comes next](diagrams/dfx.svg)

| Review | The question | Example on an AI server |
|---|---|---|
| DFM, manufacturing | Can it be built at good yield? | Spacing around large packages; even copper to limit bending |
| DFA, assembly | Can it be put together fast and correctly? | Connectors that fit one way; cables that can be reached |
| DFT, test | Can each fault be found early? | Test points and boundary scan where probes cannot reach |
| DFR, reliability | Will it last? | Solder joint life, vibration and shipping |
| DFS, service | Can it be fixed quickly? | Swapping a tray without draining the rack |
| DFSC, supply chain | Are there second sources? | Approved alternatives for cold plates and connectors |

**What Hyve shows publicly.** A [process engineer ad](https://workopia.io/jobs/a7c74b85473696b375af4977aaae9e20) asks for DFM, assembly and failure-risk (PFMEA) skills. A [launch engineer ad](https://workopia.io/jobs/4930d5c2f448978e08cef6390380175d) covers Reno. Hyve also describes [its own test automation and in-house failure analysis](https://www.hyvesolutions.com/products-page/pcba), including acoustic and non-destructive inspection.

## From board to rack

![From bare board to shipped rack](diagrams/smt.svg)

## Large packages and warpage

A BGA, or ball grid array, is a chip package that connects through solder balls underneath. AI processors use very large ones, and they bend when heated because their layers expand at different rates.

![How a large package warps in the oven](diagrams/warp.svg)

Lead-free boards are typically soaked at 150–200°C, and the solder melts at [about 217°C](https://jlcpcb.com/blog/reflow-soldering-profile-explained).

| Factor | Typical figure | Why it matters |
|---|---|---|
| GPU package size | [55–75 mm](https://www.nextpcb.com/blog/gpu-board-assembly-manufacturing) a side | Bigger packages bend more at the corners |
| Connections | 5,000–15,000+ balls | One bad joint can fail the board |
| Expansion | Silicon about 3 ppm/°C; package base 16–18 | The mismatch causes the bending |
| Temperature spread | Up to 15–25°C across a board | One area can be too cold while another is too hot |
| Board size | 500–750 mm on the longest AI baseboards | Many lines handle about 300 x 400 mm |
| Repairs | One or two per location, as a rule | Scrap on these boards is very expensive |

**Head-in-pillow** is the classic result. The ball lifts off the paste, forms a skin and then rests in the solder without joining. It [can pass an electrical test](https://www.allaboutcircuits.com/industry-articles/how-soc-integration-impacts-smt-assembly-yield/) and fail later.

### How factories control it

| Step | Control |
|---|---|
| Before build | Get warpage data by temperature from the chip supplier; agree limits; bake out moisture |
| Paste | Adjust the stencil at the corners; inspect every deposit |
| Oven | Slower heating, nitrogen, board supports, and vacuum to cut voids |
| Inspection | 3D X-ray, because [flat X-ray struggles](https://www.allaboutcircuits.com/industry-articles/how-soc-integration-impacts-smt-assembly-yield/) to see this fault |
| Launch | Cut open or pull apart sample joints to confirm what the X-ray shows |
| Design | Balance copper, stiffen the board and keep heavy parts away from the corners |

## Test (DFT)

- Dense boards leave little room for probes, so tests must be designed in: boundary scan, built-in self-test and loopback on fast links.
- The order matters. Find paste faults before parts are placed, and joint faults before a cold plate covers them.
- Burn-in for AI boards can take [48–72 hours](https://www.nextpcb.com/blog/gpu-board-assembly-manufacturing). It ties up power, cooling and cash, so test capacity can limit output.

## Liquid cooling

![How the heat leaves the rack](diagrams/loop.svg)

![Where a liquid-cooled rack can fail](diagrams/leak.svg)

An [Open Compute Project paper](https://opencompute.org/documents/acs-cold-plate-leak-detection-and-intervention-white-paper-pdf-1) treats every connection as a possible leak point.

- **Worn seals.** Repeated use of quick disconnects, plus sideways pull from hoses, caused slow leaks at one site.
- **Wrong materials.** A low-cost seal that did not suit the coolant leaked slowly and went undetected. Mixed metals can [corrode and block cold plates](https://www.datacenterdynamics.com/en/opinions/overcoming-five-common-direct-liquid-cooling-specification-challenges/).
- **Leak tests.** Common methods are a pressure hold with dry nitrogen, a hydrogen mix with a hand detector, and helium testing in a vacuum chamber, which is the most sensitive.
- **Cleanliness.** Plain compressed air adds moisture and dirt, so it should not be used as a test gas.
- **Wet or dry shipping.** Hyve [offers both](https://www.hyvesolutions.com/services/liquid-cooling). Wet racks are quicker to start but heavier, and can freeze or leak in transit. Dry racks need filling and testing on site. The trade-off is my assessment.

## What each product asks of the factory

| Product | Hardest problem | What to prepare |
|---|---|---|
| Orion, liquid-cooled 2U | Large packages plus cold plates | Warpage control, even cold plate pressure, leak tests |
| Apex 6U, air-cooled | Eight heavy cards, 14 fans, up to 3,200 W supplies | Card support, airflow and full-power test |
| Atlas 5U, 112 drives | About 315 lb when full | Lifting aids, vibration, drive test time |
| NexLink, 51.2 Tbps | 512 lanes of 100G | Low-loss board material, signal test, port wear |
| Boards from Reno | New lines and new staff | Same process and test limits as existing lines |

This table is my assessment, based on Hyve's datasheets.

## A scorecard for the first year

| Measure | What it shows |
|---|---|
| First-pass yield, by board and by rack | Whether design and process fit together |
| Escapes: faults found at the next stage | Whether test is in the right place |
| Leak rate per 1,000 connections | Whether liquid cooling is under control |
| Days from first build to steady output | Whether launches are getting faster |
| Design changes after release | Whether DFx reviews happen early enough |
| Test hours per rack | Whether test will limit growth |

## Why this suits Jack

Jack's background joins design, quality and launch. Manufacturing enablement sits exactly between them. Examples of hands-on factory work would help.
