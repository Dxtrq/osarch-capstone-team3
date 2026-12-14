# Architecture

Client: **Nomad Pixel Games** (variant 8), 12 people: 5 programmers, 4 artists, 2 testers, 1 producer.
Status: first version, Milestone 1 (13.12.2026). Parts marked *planned* are not built yet.
  
## Diagram

```mermaid
flowchart TB
    net(("Internet"))
    subgraph host["Team laptop - VirtualBox"]
        gw["NAT gateway<br/>10.80.8.1"]
        subgraph lan["NAT Network npg-office - 10.80.8.0/24"]
            srv["npg-srv01<br/>Ubuntu Server 26.04 LTS<br/>10.80.8.10<br/>file server for large assets (planned)<br/>nightly clean-up + report (planned)"]
            ws["npg-ws01<br/>Windows 11 Enterprise<br/>10.80.8.21<br/>stands for every staff PC"]
        end
        adm["Laptop terminal<br/>127.0.0.1:2210"]
    end
    net --- gw
    gw --- srv
    gw --- ws
    ws <-- "ping today, SMB 445 (planned)" --> srv
    adm -. "SSH, forwarded to port 22" .-> srv
```

## Nodes

| Node | System | Address | Memory / vCPU | Role |
|---|---|---|---|---|
| `npg-srv01` | Ubuntu Server 26.04.1 LTS | 10.80.8.10 | 2 GB / 2 | The one place for big files. Clean-up job and its report. |
| `npg-ws01` | Windows 11 Enterprise Evaluation | 10.80.8.21 | 4 GB / 2 | A typical staff PC: programmer, artist, tester or producer. |

`npg-ws01` is the name of the virtual machine. Inside Windows the computer is still called `LAB02-WINDOWS`; we rename it in Milestone 2.

Two nodes are enough to show the design, because all twelve staff PCs play the same role on the network: they are clients of one server. A second client would repeat the first one.

The server gets less memory than the PC. It has no desktop and will mostly copy files, while Windows 11 is slow below 4 GB.

## Network

| Setting | Value |
|---|---|
| Type | VirtualBox NAT Network, name `npg-office` |
| Range | 10.80.8.0/24 |
| Gateway / DHCP server | 10.80.8.1 / 10.80.8.2 |
| Fixed addresses | `npg-srv01` = .10, `npg-ws01` = .21 (DHCP reservations) |
| Address plan | .10-.19 servers, .20-.99 reserved staff PCs, .100-.199 DHCP pool for new machines |
| From outside | Only SSH to the server, from the laptop itself: `127.0.0.1:2210` to `10.80.8.10:22` |

**Why one flat network.** Everybody in the studio needs the same server, and the client did not ask to keep departments apart. Who may open which folder will be decided by groups on the server, not by subnets. A second subnet would need a router between the PCs and the largest traffic in the company.

**Why the server address never changes.** Every PC will have a mapped drive that points to it. If the address moved, twelve people would lose their files at the same time.

**Why 10.80.8.0/24.** 10.0.2.0/24 is VirtualBox's own default and is already used by our lab machines, and 192.168.x.x is common at home and on campus. A range of our own cannot be confused with either of them.

Alternatives and cost are in [decisions.md](decisions.md).

## How it was created

```
VBoxManage natnetwork add --netname npg-office --network 10.80.8.0/24 --enable --dhcp on
VBoxManage natnetwork start --netname npg-office
VBoxManage dhcpserver modify --network=npg-office --lower-ip=10.80.8.100 --upper-ip=10.80.8.199
VBoxManage dhcpserver modify --network=npg-office --vm=npg-srv01 --nic=1 --fixed-address=10.80.8.10
VBoxManage dhcpserver modify --network=npg-office --vm=npg-ws01 --nic=1 --fixed-address=10.80.8.21
VBoxManage natnetwork modify --netname npg-office --port-forward-4 "ssh-srv01:tcp:[127.0.0.1]:2210:[10.80.8.10]:22"
```

Proof that the nodes reach each other: [../evidence/ping-both-ways.md](../evidence/ping-both-ways.md).

## Next

- Separate virtual disk for the assets on `npg-srv01`, then the share and its groups.
- Onboarding and inventory scripts (Milestone 2, 27.12).
- Nightly clean-up with a report, runbooks (Milestone 3, 10.01).
