# Decision log

One entry per real choice: what we considered, what we chose, why, and what it costs us.
Newest decisions go to the bottom.

| # | Decision | Date | State |
|---|---|---|---|
| 1 | Network between the nodes | 13.12.2026 | built and tested |
| 2 | How the nodes get their addresses | 13.12.2026 | built and tested |
| 3 | What the file server runs | 13.12.2026 | chosen, not built yet |
| 4 | Gap in the request: nothing protects the one copy | 13.12.2026 | open, to be closed by Milestone 3 |

## 1. Network between the nodes

**Considered**

- *Plain NAT.* The VirtualBox default. Both machines get internet, but each sits behind its own NAT and they cannot reach each other.
- *Host-only.* The machines see each other and the laptop, but have no internet, so `apt` and Windows Update stop working.
- *Bridged.* The machines become ordinary devices on the real network. Our addresses would then depend on whose Wi-Fi we are on, and on campus a network we do not control would decide whether the demo works.
- *NAT Network.* One private network with a shared gateway: the machines see each other and the internet, and nothing outside can open a connection to them.

**Chose:** NAT Network `npg-office`, 10.80.8.0/24.

**Why:** it is the only option of the four where the nodes reach each other, have internet, and keep the same addresses on every laptop and in every room. It also looks like the real studio: one private network behind a router.

**Cost:** 0 KZT. The laptop cannot open the server directly, so we had to add a port forward for SSH (`127.0.0.1:2210`) and must add another one for anything else we want to reach from the laptop.

## 2. How the nodes get their addresses

**Considered**

- *Plain DHCP.* Nothing to set up, but the server's address may change, and every mapped drive in the studio points to it.
- *Static address typed on each machine* (netplan on Ubuntu, adapter settings on Windows). Does not depend on DHCP. The settings live in two places in two formats, and two machines can be given the same address by mistake.
- *DHCP reservation.* The machine asks for an address as usual, and the DHCP server always gives it the same one.

**Chose:** DHCP reservations: `npg-srv01` is always .10 and `npg-ws01` is always .21. New machines get .100-.199 until we give them a fixed place.

**Why:** the whole address plan is in one place, and a replaced or reinstalled PC needs no network settings. In the real office the router does the same job.

**Cost:** 0 KZT. The reservation is tied to the network card, so a new card or a re-created VM needs a new reservation. If DHCP is down when a machine starts, it gets no address. That makes DHCP a candidate for one of our runbooks.

## 3. What the file server runs

**Considered**

- *Samba on the Linux node.* Windows opens it as an ordinary network drive. Permissions follow Linux groups.
- *NFS.* Natural between Linux machines, but the staff PCs run Windows, where the NFS client is an extra feature and user mapping has to be set up.
- *Cloud storage.* No server to look after. The files are very large, so every open and save would depend on the office internet line, and the fee grows with the amount of data.
- *Git with large-file support.* Keeps old versions, which is good for code and game projects, but artists would need to learn it, and the request is about one place for files, not about versions.

**Chose:** Samba on `npg-srv01`, on its own virtual disk for the assets.

**Why:** the artists get a drive letter and change nothing in how they work, and the files travel over the local network. A separate disk means that full asset storage cannot stop the operating system itself.

**Cost:** 0 KZT for software. One more service for us to update and watch. The price of the real server and its disks goes into `hardware-standard.md` by Milestone 2.

## 4. Gap in the request: nothing protects the one copy

Dina asked for *one place for our big files*. Today the files are copied between PCs, which is messy, but it also means that a lost file usually still exists on somebody else's PC. After the move there is exactly one copy. If the server disk fails, or somebody deletes the wrong folder, the studio loses the art of the whole game. The request says nothing about this.

The nightly clean-up makes it sharper: a job that deletes files by itself must never be able to reach real work.

**Considered so far**

- *Leave it and tell the client.* Free, but the first disk failure would be our fault.
- *Second disk in the server with a nightly copy.* Covers a failed disk and a deleted file. Does not cover theft or fire.
- *Second disk plus a copy that leaves the office.* Covers everything, costs a drive and somebody's attention every week.

**Leaning towards:** the second disk with a nightly copy as the minimum, and a clean-up that only works inside a fixed list of cache and temporary folders and never in the assets folder. We will decide when the share is built and we know how much space it needs, and write the final choice and its price here.
