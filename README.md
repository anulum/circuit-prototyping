<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PROTOTYPING — repository foundation
-->

<p align="center">
  <img src="docs/assets/circuit-prototyping_header.png" width="1280" alt="Circuit Prototyping: FPGA emulation and prototype runs of one pinned chip design: design intake, ASIC-to-FPGA conversion with every substitution recorded, partition, inter-FPGA links, runs, debug captures and the host side of a hybrid run">
</p>

# Circuit Prototyping

[![Repository correctness](https://github.com/anulum/circuit-prototyping/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/circuit-prototyping/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/circuit-prototyping)](https://api.reuse.software/info/github.com/anulum/circuit-prototyping)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17591/badge)](https://www.bestpractices.dev/projects/17591)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24984753.svg)](https://doi.org/10.5281/zenodo.24984753)

Circuit Prototyping is being built to turn one pinned chip design into FPGA emulation and prototype runs whose evidence can be checked afterwards. That evidence covers the design taken in, every substitution made for the FPGA, the partition across FPGAs, the links between them, the run itself, the debug captures and the host side of a hybrid run.

Circuit Prototyping is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no intake, conversion, partition or run command, no registered record format, and no board, bitstream or prototype run.

## Boundary

This project owns the planned prototyping records:

- design intake;
- ASIC-to-FPGA conversion;
- partition;
- inter-FPGA interconnect;
- prototype run;
- debug capture;
- host co-emulation binding.

**What it imports:** only Circuit Core and Circuit Technology.

**What it reads but does not own:**

| Repository | What this project takes from it |
|---|---|
| Circuit Technology | board and toolchain profiles |
| Circuit Digital | RTL, formal results and synthesis |
| Circuit Flow | run plans |
| Circuit Lab | timebase association and bring-up |
| Circuit Acceptance | acceptance plans |

These are read as records, never as code imports.

**Instruments it registers with:**

- Loop Timing Witness, Spike Log, Sim-Real Witness and Bitstream Evidence CI;
- Evidence Manifest Toolkit, which supplies shared evidence operations.

SC-NeuroCore's existing board flows move here when the split plan reaches them.

**What a prototype is not:**

- **It is not the chip.**
- **A stand-in is a substitution, never an equivalent.** This covers an FPGA stand-in for a physical entropy source or for a memory PHY.
- **An encrypted third-party block stays a black box.** Only its vendor's flow processes it, and no open-flow claim is made about it.
- **Fit and timing figures are tool estimates, not measurements.**
- **Real-time claims need native rate.** An interface that runs below its native rate is time-scaled, and it supports no real-time claim.
- **One board unit supports no population or yield statement.**
- **"Equivalent" needs an unbounded proof.** It is stated only on such a proof. A bounded proof is stated with its depth.

## Current tooling

**The repository controls.** They inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and the inventory;
- preflight orchestration.

**The metadata.** It declares architecture-only maturity, and its domain capability and claim inventories are empty.

**How to run them.**

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the scope.

## Intended evidence

A run record will name, for every phase, whether that phase was virtual, built or physical. It will bind:

- the bitstream evidence;
- the firmware;
- the captured streams;
- the toolchain identity.

**Hybrid runs.** A hybrid run also binds its host-side transactors and virtual-platform models, by digest.

**Physical runs.** A physical run is an evaluation under conditions declared beforehand: temperature, voltage, clock, the number of trials, the acceptance rule, the unit of replication, and whether the claim covers one serial-numbered unit or a population of devices. It is never a training reward. A latency figure names where it was measured: on the fabric, or as seen by the host, which includes the bus, driver and operating system.

**Formats.** None of these formats is registered or qualified by this foundation.

## Documentation and support

Read:

- [Architecture](ARCHITECTURE.md);
- [support](SUPPORT.md);
- [security reporting](SECURITY.md);
- [citation metadata](CITATION.cff).

**Not claimed:**

- a hosted service or released package;
- a board, a performed run or a measured figure.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-11-22. Requests for permission: contact the
rightsholder through the contact listed in this repository.
