<p align="center"><img src=".github/assets/simplego_server_banner.png" alt="SimpleGo Server" width="100%"></p>

<h1 align="center">SimpleGo Server</h1>

<p align="center">
  <strong>Our own relay servers for the SimpleGo suite, onion only.</strong><br>
  SimpleGo Server is our fork of SimpleXMQ: the SMP relay for messages and the XFTP relay for files, with hardened defaults and nothing that the SimpleGo suite does not need.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-blue.svg" alt="License"></a>
  <a href="#status"><img src="https://img.shields.io/badge/version-0.1.0--alpha-orange.svg" alt="Version"></a>
  <a href="#status"><img src="https://img.shields.io/badge/platform-Debian%2013-lightgrey.svg" alt="Platform"></a>
</p>

---

## What it is

SimpleGo Server runs the relays that carry the messages and files of the SimpleGo suite. The relays are reached only as Tor onion services. They pass on encrypted data; they do not hold the keys to read it.

We build on SimpleXMQ, the open-source server software of the SimpleX network, and keep it as our own fork for these reasons:

- **We decide what goes in.** The relays carry only what the SimpleGo suite uses. Parts the suite does not need are taken out, so there is less code to run and to check.
- **Hardening as built-in defaults.** Safe settings are part of the software itself, not a list of steps that each operator has to remember.
- **A signed package.** The server is delivered as a signed Debian package, so an installation can be checked against what we built.
- **Its own name.** SimpleGo Server is clearly our software, distinct from the upstream project and its operators.
- **Public source.** The full source is public under the AGPL-3.0, like the upstream project.

---

## Status

Version `0.1.0-alpha`.

The first commits rebrand the repository. Next come, in this order: removing what the suite does not need, rebranding the program names, hardened defaults and a signed Debian package. Until then the code is the upstream code at the base commit named below.

---

## The SimpleGo security suite

SimpleGo is one suite of parts that work together. Every part is open source.

| Part | Repository | What it does |
|:-----|:-----------|:-------------|
| SimpleGo Messenger | [simplego-messenger](https://github.com/IT-and-MORE-Systems/simplego-messenger) | The messenger on the phone, today on a Pixel with GrapheneOS; the iPhone app is in preparation |
| SimpleGo Desktop | [simplego-messenger/desktop](https://github.com/IT-and-MORE-Systems/simplego-messenger/tree/main/apps/multiplatform/desktop) | The same messenger on the laptop; runs inside SimpleGo OS |
| SimpleGo OS | [simplego-os](https://github.com/IT-and-MORE-Systems/simplego-os) | The hardened laptop system; off means encrypted |
| SimpleGo Server | [simplego-server](https://github.com/IT-and-MORE-Systems/simplego-server) | Our own relay servers for messages and files, onion only |
| SimpleGo Phone | [simplego-phone](https://github.com/IT-and-MORE-Systems/simplego-phone) | Our own phone with an ESP32-P4 and a touchscreen |
| SimpleGo Hardware | [SimpleGo](https://github.com/IT-and-MORE-Systems/SimpleGo) | The ESP32 messenger: dedicated secure communication devices |
| SimpleGo MCU | [simplego-mcu](https://github.com/IT-and-MORE-Systems/simplego-mcu) | Control and automation on ESP32 microcontrollers |
| SimpleGo Provisioning | [simplego-provisioning](https://github.com/IT-and-MORE-Systems/simplego-provisioning) | The admin tool: checks, prepares, activates and delivers every device of a customer, sets its options, prepares its groups and directory |
| SimpleGo Distribution | [simplego-distribution](https://github.com/IT-and-MORE-Systems/simplego-distribution) | Install images and packages, built from source |

Website: [simplego.dev](https://simplego.dev)

---

## Documentation

| Resource | Link |
|:---------|:-----|
| Security policy | [SECURITY.md](SECURITY.md) |
| Contributing guidelines | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Legal notices | [docs/LEGAL.md](docs/LEGAL.md) |
| Trademark notice | [docs/TRADEMARK.md](docs/TRADEMARK.md) |
| Disclaimer | [docs/DISCLAIMER.md](docs/DISCLAIMER.md) |
| Upstream documentation | [github.com/simplex-chat/simplexmq](https://github.com/simplex-chat/simplexmq) |

Security vulnerabilities should be reported privately via GitHub's [vulnerability reporting](https://github.com/IT-and-MORE-Systems/simplego-server/security) feature.

---

## Upstream

SimpleGo Server is based on [SimpleXMQ](https://github.com/simplex-chat/simplexmq) by SimpleX Chat Ltd.

| | |
|:--|:--|
| Upstream repository | [simplex-chat/simplexmq](https://github.com/simplex-chat/simplexmq) |
| Base commit | `76c2bd1` (`v7.1.0-7-g76c2bd11`: seven commits after the tag `v7.1.0`, package version 7.1.1.0) |

Security fixes from upstream are taken over at once.

---

## License

| Component | License |
|:----------|:--------|
| Software | [AGPL-3.0](LICENSE) |

Every upstream copyright notice is kept.

## Acknowledgments

[SimpleXMQ](https://github.com/simplex-chat/simplexmq) by [SimpleX Chat Ltd](https://simplex.chat/) (SMP and XFTP servers) - [Tor](https://www.torproject.org/) (onion services) - [Debian](https://www.debian.org/) (base system)

---

<p align="center">
  <i>SimpleGo Server is an independent open-source project by IT and More Systems, Recklinghausen, Germany.</i><br>
  <i>SimpleGo uses the open-source SimpleX Messaging Protocol (AGPL-3.0) for interoperable message delivery and Tor for anonymous networking.</i><br>
  <i>It is not affiliated with or endorsed by any third party. See <a href="docs/DISCLAIMER.md">docs/DISCLAIMER.md</a> for full legal notices.</i>
</p>

<p align="center">
  <strong>SimpleGo Server - Our own relays, onion only.</strong>
</p>
