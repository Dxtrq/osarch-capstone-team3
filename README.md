# Nomad Pixel Games - standard IT environment

Capstone project, IFT 103 Operating System Architecture, Innotech University, Almaty.
**Team 3** · **Variant 8, Nomad Pixel Games**

The client is a game studio of 12 people: 5 programmers, 4 artists, 2 testers and a producer. Huge art files are copied between PCs, and the disks fill up every week. Dina A., the producer, wrote:

> We need one place for our big files, and the PCs must stop filling up with junk.

We are building a file server for large assets on Linux, Windows PCs that use it, and a nightly clean-up of build caches and temporary files that writes a report.

## State of the project

| Part | State |
|---|---|
| Network and both nodes | works, both nodes ping each other: [evidence/ping-both-ways.md](evidence/ping-both-ways.md) |
| Architecture and first decisions | written, first version |
| Onboarding, inventory, hardware standard | Milestone 2, 27.12.2026 |
| File share, nightly clean-up, 3 runbooks, walkthrough | Milestone 3, 10.01.2027 |

## The environment

| Node | System | Address | Role |
|---|---|---|---|
| `npg-srv01` | Ubuntu Server 26.04.1 LTS | 10.80.8.10 | file server, clean-up job |
| `npg-ws01` | Windows 11 Enterprise Evaluation | 10.80.8.21 | staff PC |

Both are VirtualBox machines on the NAT Network `npg-office` (10.80.8.0/24). Diagram and reasons: [docs/architecture.md](docs/architecture.md).

Quick check that it is running: `ping 10.80.8.10` on Windows and `ping -c 4 10.80.8.21` on Ubuntu both get answers.

## Team

| Member | Main responsibility |
|---|---|
| Damir Balagazinov | Network, Linux node, file share, nightly clean-up |
| Alzhan Akhmetov | Windows node, onboarding and inventory in PowerShell |
| Alikhan Baimagambet | Onboarding in bash, hardware standard, runbooks, deployment walkthrough |

Everybody reviews what the others wrote, because at the defence each of us answers for every file. Who did what, week by week: [BUILD-LOG.md](BUILD-LOG.md).

## Repository

```
README.md            this file
BUILD-LOG.md         who did what, week by week
docs/                architecture, decisions, hardware standard (Milestone 2)
scripts/bash/        scripts that run on the server
scripts/powershell/  scripts that run on Windows
runbooks/            the three most likely failures
evidence/            proof that it works, deployment walkthrough, screenshots
```
