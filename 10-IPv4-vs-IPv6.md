# IPv4 vs IPv6

## Part 2: IPv6

### What changed and why

- original motivation was the IPv4 address exhaustion
- adoption has been *very* slow... we're ~30 years in and still not done

#### What's taking so long?

- IPv6 is **not** backward compatible; an IPv6-only host cannot talk to an IPv4-only host without something in the middle translating
- for a long time, no point in turning on IPv6; everyone you wanted was still on IPv4, and you had to keep running IPv4 anyway
    - you pay twice (two stacks, two firewall rulesets, two sets of bugs) before you see any benefit
    - chicken-and-egg problem; nobody wants to go first
- it *is* happening... slowly. [Google's IPv6 stats](https://www.google.com/intl/en/ipv6/statistics.html) track percentage of users reaching Google over IPv6; climbing steadily and now roughly 50%
    - mobile carriers pushed this hard (more on that later)

### IPv6 addresses

- **128-bit addresses** vs. IPv4's 32-bit
    - written as 8 groups of 4 hex digits: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
    - leading zeros in each group can be dropped: `2001:db8:85a3:0:0:8a2e:370:7334`
    - *one* run of consecutive all-zero groups can be collapsed to `::`: `2001:db8:85a3::8a2e:370:7334`
        - only **one** `::` per address, otherwise it's ambiguous how many zeros each group swallowed
- 2¹²⁸ = **~340 undecillion** addresses (~3.4 × 10³⁸, or 340,000,000,000,000,000,000,000,000,000,000,000,000)
    - or about 670 quadrillion addresses per square millimeter of the surface of the Earth
- should ACTUALLY be enough for the foreseeable future

#### Two syntax gotchas you'll hit in real life

- **URLs need square brackets**: `http://[::1]:8080/` without them, nothing can tell where the address stops and the port number starts, since both use `:`
    - same reason `ss`, logs, and config files tend to print `[::1]:8080`
- **Link-local addresses need a zone/scope ID**, the `%something` suffix you'll see hanging off `fe80::` addresses
    - every interface has its *own* `fe80::` address, and those ranges aren't routable, so the address alone doesn't say which wire to send on
    - `fe80::abcd` is ambiguous; `fe80::abcd%enp0s1` means "that address, on *this* link"

Quick IPv6 demo. Find the interface name for your link-local address:

```
$ ip -6 addr show scope link    # linux
2: enp0s1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    inet6 fe80::a1b2:c3d4:e5f6:7890/64 scope link noprefixroute
# "enp0s1" is what we're looking for there

$ ifconfig | grep "inet6 fe80"  # macOS
# en0 is Wi-Fi, en1+ wired/Thunderbolt; utun* VPN/iCloud Private Relay, awdl0 is AirDrop
```

Then ping the all-nodes **multicast** group on that link (using the name you found) to find nearby systems:

```
$ ping -c3 ff02::1%enp0s1  # linux
$ ping6 -c 3 ff02::1%en0   # macOS
```

- every IPv6 host on the segment answers the ping (including the sending host)
- plain `ping` handles IPv4 and IPv6 automatically on modern Linux; use `-6`/`-4` to force one

### IPv6 special addresses

| Address | Spot it by | Purpose |
|---|---|---|
| `::1` | exactly `::1` | Loopback (equivalent to `127.0.0.1`) |
| `::` | exactly `::` | Unspecified ("no address yet", or "bind to everything", like `0.0.0.0`) |
| `fe80::/10` | starts with `fe80` | Link-local (auto-configured, not routable; in practice always a `/64`) |
| `fc00::/7` | starts with `fd` | **Unique Local Address (ULA)**, the IPv6 version of the RFC 1918 private ranges. Only `fd00::/8` is actually used. |
| `ff00::/8` | starts with `ff` | Multicast (IPv6's version of broadcast) |
| `2000::/3` | starts with `2` or `3` | Global unicast (publicly routable), the range IANA currently hands out |

That middle column is the one people remember. You recognize the special IPv6 address the same way you do `10.` or `192.168.` in IPv4: by looking at the front.

The ULA row is a weird one. `fc00::/7` leaves the 8th bit free, so the range has two halves, and only one of them was ever defined: `fd00::/8` for prefixes you generate yourself at random. The `fc00::/8` half was set aside for prefixes handed out by some central registry, which never happened. So the registered range starts with `fc`, but every ULA you will ever meet starts with `fd`.

Global unicast is similarly confusing. `2000::/3` means the first three bits are `001`, which is why the only possible leading digits are `2` and `3`.


### Key differences from IPv4

- **No broadcast**: IPv6 replaces broadcast with [multicast](https://en.wikipedia.org/wiki/Multicast_address#IPv6) and [anycast](https://en.wikipedia.org/wiki/Anycast)
    - "all nodes on this link" = multicast to `ff02::1`
    - the efficiency win comes from *targeted* multicast groups; see NDP below
- **Stateless Address Autoconfiguration ([SLAAC](https://en.wikipedia.org/wiki/IPv6#Stateless_address_autoconfiguration_(SLAAC)))**: devices can self-assign a global address without DHCP
    - the router advertises the network prefix; the device appends a unique host portion
    - originally used the device's MAC address to generate the host portion (privacy implications below)
- **Simplified header**: IPv6 header is actually *simpler* than IPv4's
    - IPv4 had a variable-length header (20–60 bytes) with optional fields; IPv6 uses a fixed 40-byte header + optional extension headers chained after it
    - two concrete reasons routers do less work per packet:
        - **no header checksum** = IPv4 routers had to recompute it at *every* hop (because the TTL changes); IPv6 just drops the field and lets the layers above and below catch errors
        - **no router fragmentation** = IPv4 routers could chop up a too-big packet mid-flight; in IPv6 only the sender fragments, and routers just return "packet too big" and let the sender sort it out
- **Neighbor Discovery Protocol ([NDP](https://en.wikipedia.org/wiki/Neighbor_Discovery_Protocol))** replaces [ARP](https://en.wikipedia.org/wiki/Address_Resolution_Protocol)
    - ARP was IPv4's way of asking "who has IP `192.168.1.1`? Tell me your MAC."
        - it shouted that question at *every* machine on the network, and every NIC had to wake up and consider it
    - NDP does the same job but is part of the IPv6 protocol proper (ICMPv6), not a separate protocol
    - and it's politer about it: each host joins a **solicited-node multicast** group (`ff02::1:ffXX:XXXX`) derived from the last 24 bits of its address
        - "who has this address?" goes only to that group, usually exactly one machine's NIC bothers to wake up
        - *this* is the real efficiency win over broadcast

### IPv4 vs. IPv6 network size

| | IPv4 | IPv6 |
|---|---|---|
| Address length | 32-bit | 128-bit |
| Total addresses | ~4.3 billion | ~340 undecillion |
| Usable public addresses | ~3.7 billion (minus reservations) | every person on Earth could have many trillions |
| Typical subnet | `/24` = 254 hosts | `/64` = 18 quintillion hosts (standard subnet size) |
| Practical reality | Stretched thin via NAT | Enough to give every device a globally unique public address |

The standard subnet size in IPv6 is a **/64** only because SLAAC (above) requires a 64-bit host portion to work. There are more /64 subnets (2⁶⁴ ≈ 18 quintillion) than IPv4 has *total addresses* by a factor of about four billion.

- you *can* route longer prefixes... a `/127` on a point-to-point link between two routers is actually the recommended practice ([RFC 6164](https://www.rfc-editor.org/rfc/rfc6164))
- but on any normal network where hosts autoconfigure themselves, hand out a /64 and don't overthink it
- yes, this means your home connection's /64 "wastes" 18 quintillion addresses on your six devices. That's fine. That was the point.

---

## Living in both worlds: dual-stack

Since IPv6 can't talk to IPv4 directly, basically everything runs **both** stacks at once. This is where IPv6 actually shows up in most of our environments.

### Happy Eyeballs

- your laptop has an IPv4 address *and* an IPv6 address; `example.com` has an `A` record (IPv4) *and* an `AAAA` record (IPv6). Which do you use?
- the naive answer "prefer IPv6" is a trap: if the IPv6 path is broken somewhere, you sit there waiting for a TCP timeout before falling back
    - this was a genuine plague around 2010, and turning on IPv6 made the whole internet feel broken for many users
- the fix is [Happy Eyeballs](https://www.rfc-editor.org/rfc/rfc8305) (RFC 8305): start the IPv6 connection, and if it hasn't completed within ~250ms, fire off an IPv4 attempt in parallel and take whichever wins
- this is why a broken IPv6 path often appears in bug reports as "the site is kind of slow sometimes" instead of "the site is down"
    - those are *much* harder bugs to chase because the failure is hidden by a successful fallback
    - if you're ever debugging mystery latency, `curl -4` vs `curl -6` is a great first thing to try

### Things that will surprise you

- `localhost` may resolve to `::1` before `127.0.0.1`; if your server bound only to `127.0.0.1`, clients get a confusing connection refused
    - binding to `::` with dual-stack sockets usually catches both
- `getaddrinfo` returns a *list* in preference order; code that grabs the first result and gives up is a common bug
- firewall rules are **separate**: on Linux, `iptables` and `ip6tables` are different rulesets (nftables unifies them). A carefully firewalled IPv4 host can be wide open over IPv6.

---

## Is NAT Still Relevant with IPv6?

### The short answer: no, but translation didn't exactly disappear...

- IPv6 was explicitly designed to eliminate the need for NAT
- with 2¹²⁸ addresses, every device can have its own globally unique, publicly routable address
- No address sharing = no NAT required for connectivity
- ...but while IPv4 is still around, you'll meet its descendants constantly

Several variants of NAT exist for different combinations of IPv4 and IPv6. The names look cryptic but aren't: **the digits are the IP versions on each side of the translator**.

- **NAT44** = IPv4 in, IPv4 out. Plain old NAT, what your home router does. Nobody bothered calling it NAT44 until the other combinations existed.
- **NAT64** = IPv6 in, IPv4 out
- **NAT66** = IPv6 on both sides
- **464XLAT** = translated twice, IPv4 to IPv6 and back to IPv4

The two you'll actually encounter in the wild:

- **[CGNAT](https://en.wikipedia.org/wiki/Carrier-grade_NAT)** (Carrier-Grade NAT): your ISP NATs many customers behind one public IPv4, so you have NAT on top of your home NAT. Common with newer/smaller ISPs running low on addresses.
- **[NAT64](https://en.wikipedia.org/wiki/NAT64) + DNS64**: lets an IPv6-only client reach IPv4-only servers. Mobile carriers like T-Mobile run IPv6-only networks and use this to bridge the gap.
    - **[464XLAT](https://en.wikipedia.org/wiki/464XLAT)** pairs with NAT64 to handle apps that hardcode IPv4 addresses. Most smartphones use this transparently.

- so your phone is quite likely IPv6-only at the network layer, invisibly translating for you
- practical warning: **if an app ever hardcodes IPv4 literals or assumes a 4-byte address, it may already be broken on mobile.** Use hostnames, not bare addresses.

### And IPv6-to-IPv6 translation exists too

IPv6 NAT is rare as a *deliberate* network design. Your home router almost certainly doesn't do it, and you may go an entire career without ever configuring it on purpose. Most of the translation you pass through is somebody else's, upstream at the ISP or mobile carrier (the CGNAT and NAT64 above).

But it may turn up on your machine in two unexpected places:

- **containers**: podman and docker will happily NAT IPv6 for you (demo shortly!)
- **virtual machines**: depends on the VM's network mode, and the two common outcomes are opposite
    - **libvirt/KVM on RHEL** typically gives guests *no IPv6 at all* by default. The stock `virbr0` network is IPv4-only (`192.168.122.0/24`). You have to add an IPv6 block to the network definition by hand before anything IPv6 happens, NAT or otherwise.
    - **desktop hypervisors** (UTM, VirtualBox, VMware, Parallels) default to a "shared" or "NAT" mode that *does* translate IPv6 (which we'll see in that demo)

### Podman gives you IPv6 NAT

Podman has IPv6 off by default, still preferring IPv4:

```
$ podman network inspect podman | grep ipv6
     "ipv6_enabled": false,
```

Ask for IPv6 and you get a NAT with it for free:

```
$ podman network create --ipv6 v6test
$ podman run -d --name v6c --network v6test registry.access.redhat.com/ubi9/ubi sleep 300
```

What address did the container get?

(using `/proc/net/if_inet6` because UBI has no `ip` command)

```
$ podman exec v6c cat /proc/net/if_inet6
fe800000000000000cd6b2fffe7935d6 02 40 20 80     eth0
fda3c2b8e3f8df6f0000000000000002 02 40 00 80     eth0
```

Unpacked, that's `fe80::cd6:b2ff:fe79:35d6` and `fda3:c2b8:e3f8:df6f::2`. Both are worth a look:

- `fda3:...` is a **ULA** (Unique Local Address): private, not part of our routable prefix. Containers got the IPv4 treatment, private address plus translation.
    - how can you tell? It starts with `fd`. (the "spot it by" column in the "special addresses" table)
- `fe80::cd6:b2ff:...` has `ff:fe` in the middle, the giveaway for the old MAC-derived style.

So, where's the NAT? Rootless means the rules hide in a private namespace:

```
$ podman unshare --rootless-netns nft list ruleset | grep -iE 'masquerade|fd'
        ip6 saddr fd21:d48f:267b:24f::/64 jump nv_16846504_fd21-d48f-267b-24f--_nm64
        ip daddr != 224.0.0.0/4 masquerade
    chain nv_16846504_fd21-d48f-267b-24f--_nm64 {
        ip6 daddr != ::/8 masquerade
```

`masquerade` is the firewall's word for NAT, the many-to-one kind home routers do. Note there are two masquerade lines: one `ip` and one `ip6`. NAT44 and NAT66, side by side, for one container.

A **chain** here is just a named list of firewall rules that a packet gets walked through, and `jump` is a function call into one. So that first line says "if this came from the container's subnet, go run these rules." Netavark (podman's network backend) gives every network its own chain so it can add and remove a whole network's rules as one unit.

Ignore the chain's name, but it follows a pattern: `nv_` for netavark, then a hash of the network name, then our subnet `fd21:d48f:267b:24f::` with the colons swapped for dashes (nftables refuses colons in chain names), then `nm64` for the `/64`. Podman generates it from the network details so podman networks can't collide in one ruleset. Delete and recreate the network to get a different name.

Ask a web service what address we're coming from:

```
$ podman exec v6c curl -6 -s https://ifconfig.co
2605:a601:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx
```

Container sent from `fd21:...`, internet saw a global `2605:...`.

That address isn't even the VM's. This VM uses shared networking, and my macOS host masqueraded it *a second time* on the way out, and what you're seeing is my laptop's address. The packet was translated at least *twice* before it left my machine.

```
# cleanup
$ podman rm -f v6c && podman network rm v6test
```

### NAT was always just security theater, not real security

- NAT's "firewall effect" is a side effect, not a real security mechanism
    - stateful firewalls provide the same inbound-connection blocking *without* NAT
- IPv6 networks should use a stateful firewall to block unsolicited inbound connections
- the IETF's position, if you want to read the primary sources:
    - [RFC 4864 - Local Network Protection for IPv6](https://www.rfc-editor.org/rfc/rfc4864) walks through "Perceived Benefits of NAT" and shows how to get it in IPv6 *without* NAT.
    - [RFC 5902 - IAB Thoughts on IPv6 NAT](https://www.rfc-editor.org/rfc/rfc5902) takes pro-NAT arguments seriously before answering them

---

## IPv6 and privacy concerns

### The original problem: stable global addresses

- The first SLAAC implementations used the device's **MAC address** to generate the last 64 bits of its IPv6 address ([EUI-64](https://en.wikipedia.org/wiki/MAC_address#Derived_EUI-64))
    - MAC address is globally unique and burned into your hardware
    - the `/64` prefix changed as you moved between networks, but the **last 64 bits travelled with you**
    - so your address was `<coffee shop prefix>:<your laptop>`, then `<airport prefix>:<your laptop>`, then `<hotel in another country>:<your laptop>`
    - a website (or any observer) could just ignore the prefix and watch that host portion, basically a free permanent supercookie welded to your network card
    - note that NAT had been accidentally hiding this for IPv4 users, which made it feel like a *new* problem rather than a newly *visible* one

### The solution: privacy extensions

- [RFC 4941 - Privacy Extensions for SLAAC](https://www.rfc-editor.org/rfc/rfc4941), updated by [RFC 8981](https://www.rfc-editor.org/rfc/rfc8981) (2021) is the current one
    - devices generate a **random** host portion instead of using the MAC address
    - the random address rotates periodically (typically every few days)
    - on by default on **end-user** OSes: macOS, Windows, iOS, Android, desktop Linux distros
    - **usually off on Linux servers**, including RHEL. The kernel default for `use_tempaddr` is `0`. Debian and Ubuntu tend to ship it enabled, Red Hat distros generally don't. Check with `sysctl net.ipv6.conf.all.use_tempaddr` (`0` off, `1` generate but prefer the stable address, `2` generate and prefer temporary).
- so devices that do use it have **two** IPv6 addresses at once:
    - a **stable** address (used for *incoming* connections, like a server)
    - a **temporary** address (used for *outgoing* connections; rotates frequently)
    - easiest place to actually see this is a laptop. On macOS, `ifconfig en0` shows the pair tagged `secured` and `temporary`:
      ```
      inet6 2605:a601:xxxx:xxxx:... prefixlen 64 autoconf secured
      inet6 2605:a601:xxxx:xxxx:... prefixlen 64 autoconf temporary
      ```
    - on Linux `ip -6 addr` *can* show a `temporary` flag, typically only "desktop" distros
    - privacy extensions also need SLAAC to work at all. A machine that gets its address from DHCPv6 or static config has nothing to randomize, which is why a cloud VM (EC2, for instance) never shows a temporary address: the provider assigns one fixed address per interface and only routes that one.
- the "stable" one is no longer MAC-derived either on current systems
    - [RFC 7217](https://www.rfc-editor.org/rfc/rfc7217) generates it by hashing the network prefix together with a secret key the device keeps
    - result: stable *per network* (so inbound connections and your own firewall rules keep working), but completely different on the next network you join; nothing follows you around
    - this is why the IPv6 addresses in `ip addr` look like random hex these days instead of containing a recognizable `ff:fe` in the middle, which was the giveaway for EUI-64

### Remaining privacy considerations

- even with rotating addresses, the **network prefix** (first 64 bits) reveals your network/ISP/location
- privacy extensions help against *tracking across networks* but not against the network you're on right now
- IPv6 privacy is roughly equivalent to IPv4 + NAT in terms of anonymity... not better, not catastrophically worse
- for serious privacy, there are other protocols... (maybe tor?)
- how can some VPNs be problematic and leak IPv6 requests? (maybe future topic)
