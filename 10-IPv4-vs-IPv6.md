# IPv4 vs IPv6

## Part 2: IPv6

### What changed and why

- original motivation was the IPv4 address exhaustion
- the spec has a bit of a paper trail, so don't be confused if you go looking:
    - [RFC 1883](https://www.rfc-editor.org/rfc/rfc1883) (1995) the original
    - [RFC 2460](https://www.rfc-editor.org/rfc/rfc2460) (1998) the revision most people cite
    - [RFC 8200](https://www.rfc-editor.org/rfc/rfc8200) (2017) **the current standard**; if you open 2460 you'll see an "Obsoleted by" banner at the top
- adoption has been *very* slow... we're ~30 years in and still not done

#### Why is it taking so long?

- IPv6 is **not** backward compatible; an IPv6-only host simply cannot talk to an IPv4-only host without something in the middle translating
- so for a long time, turning on IPv6 bought you nothing: everyone you wanted to reach was still on IPv4, and you had to keep running IPv4 anyway
    - you pay twice (two stacks, two firewall rulesets, two sets of bugs) before you see any benefit
    - classic chicken-and-egg; nobody wants to go first
- it *is* happening though, just slowly: [Google's IPv6 stats](https://www.google.com/intl/en/ipv6/statistics.html) track the percentage of users reaching Google over IPv6; it's been climbing steadily and is now roughly **half**
    - mobile carriers pushed this hard (more on that later)

### IPv6 addresses

- **128-bit addresses** vs. IPv4's 32-bit
    - written as 8 groups of 4 hex digits: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
    - leading zeros in each group can be dropped: `2001:db8:85a3:0:0:8a2e:370:7334`
    - one run of consecutive all-zero groups can be collapsed to `::`: `2001:db8:85a3::8a2e:370:7334`
        - only **one** `::` per address, otherwise it'd be ambiguous how many zero groups each one swallowed
- 2¹²⁸ = **~340 undecillion** addresses (~3.4 × 10³⁸, or 340,000,000,000,000,000,000,000,000,000,000,000,000)
    - or about 670 quadrillion addresses per square millimeter of the surface of the Earth
- should ACTUALLY be enough for the foreseeable future

#### Two syntax gotchas you'll hit in real life

- **URLs need square brackets**: `http://[::1]:8080/` without them, nothing can tell where the address stops and the port number starts, since both use `:`
    - same reason `ss`, logs, and config files tend to print `[::1]:8080`
- **Link-local addresses need a zone/scope ID**, the `%something` suffix you'll see hanging off `fe80::` addresses
    - every interface has its *own* `fe80::` address, and those ranges aren't routable, so the address alone doesn't say which wire to send on
    - `fe80::abcd` is ambiguous; `fe80::abcd%enp1s0` means "that address, on *this* link"

To try this, first, find your actual interface names and link-local addresses:

```
$ ip -6 addr show scope link    # linux
2: enp0s1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    inet6 fe80::a1b2:c3d4:e5f6:7890/64 scope link noprefixroute

$ ifconfig | grep "inet6 fe80"  # macOS
# en0 is Wi-Fi, en1+ wired/Thunderbolt; utun* VPN/iCloud Private Relay, awdl0 is AirDrop
```

Then ping the all-nodes **multicast** group on that link to see who's out there:

```
$ ping -c3 ff02::1%enp0s1  # linux
$ ping6 -c 3 ff02::1%en0   # macOS
```

Every IPv6 host on the segment answers.

- heads up on interface names: it's **not** `eth0` on anything modern
    - RHEL and other current distros use [predictable interface names](https://www.freedesktop.org/wiki/Software/systemd/PredictableNetworkInterfaceNames/) (`enp1s0`, `ens192`, `eno1`) derived from the hardware's physical location, so they don't shuffle between boots the way `eth0`/`eth1` used to
    - if you get the name wrong, the error is genuinely confusing:
      ```
      $ ping fe80::1%eth0
      ping: fe80::1%eth0: Name or service not known
      ```
    - that looks like DNS failed, but no packet was ever sent. `getaddrinfo()` parsed the text after `%`, called `if_nametoindex("eth0")`, got nothing back, and returned the same "unknown name" error it uses for a bad hostname
- also note `ping6` is gone on current distros (RHEL 10 included). plain `ping` handles both families now, with `-6` / `-4` to force one

### IPv6 special addresses

| Address | Purpose |
|---|---|
| `::1` | Loopback (equivalent to `127.0.0.1`) |
| `::` | Unspecified ("no address yet", or "bind to everything", like `0.0.0.0`) |
| `fe80::/10` | Link-local (auto-configured, not routable; in practice always a `/64`) |
| `fc00::/7` | **Unique Local Address (ULA)**, the IPv6 version of the RFC 1918 private ranges. In practice you only use the `fd00::/8` half. |
| `ff00::/8` | Multicast |
| `2000::/3` | Global unicast (publicly routable), the range IANA currently hands out |

### Key differences from IPv4

- **No broadcast**: IPv6 replaces broadcast with [multicast](https://en.wikipedia.org/wiki/Multicast_address#IPv6) and [anycast](https://en.wikipedia.org/wiki/Anycast)
    - "all nodes on this link" = multicast to `ff02::1` (this one really is as broad as broadcast was)
    - the efficiency win comes from *targeted* multicast groups; see solicited-node multicast under NDP below
- **Stateless Address Autoconfiguration ([SLAAC](https://en.wikipedia.org/wiki/IPv6#Stateless_address_autoconfiguration_(SLAAC)))**: devices can self-assign a global address without DHCP
    - the router advertises the network prefix; the device appends a unique host portion
    - originally used the device's MAC address to generate the host portion (privacy implications below)
- **Simplified header**: IPv6 header is actually *simpler* than IPv4's
    - IPv4 had a variable-length header (20–60 bytes) with optional fields; IPv6 uses a fixed 40-byte header + optional extension headers chained after it
    - two concrete reasons routers do less work per packet:
        - **no header checksum** = IPv4 routers had to recompute it at *every* hop (because the TTL changes); IPv6 just drops the field and lets the layers above and below catch errors
        - **no router fragmentation** = IPv4 routers could chop up a too-big packet mid-flight; in IPv6 only the sender fragments, and routers just return "packet too big" and let the sender sort it out
- **IPsec built-in**: IPv6 was designed with [IPsec](https://en.wikipedia.org/wiki/IPsec) support as a first-class feature
    - it was originally *mandatory* to implement; this is where the "IPv6 is secure by default" folklore comes from
    - [RFC 6434](https://www.rfc-editor.org/rfc/rfc6434) (2011) quietly downgraded that from MUST to SHOULD, and in practice people use TLS/WireGuard/etc. instead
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
| Usable public addresses | ~3.7 billion (minus reservations) | Vast! every person on Earth could have trillions |
| Typical subnet | `/24` = 254 hosts | `/64` = 18 quintillion hosts (standard subnet size) |
| Practical reality | Stretched thin via NAT | Enough to give every device a globally unique public address |

The standard subnet size in IPv6 is a **/64**, not because routers can't handle anything longer, but because SLAAC (above) requires a 64-bit host portion to work. There are more /64 subnets in existence (2⁶⁴ ≈ 18 quintillion) than IPv4 has *total addresses*, by a factor of about four billion.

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
- `getaddrinfo` returns a *list*, in an order determined by [RFC 6724](https://www.rfc-editor.org/rfc/rfc6724); code that grabs the first result and gives up is a common bug
- firewall rules are **separate**: on Linux, `iptables` and `ip6tables` are different rulesets (nftables unifies them). A carefully firewalled IPv4 host can be wide open over IPv6.

---

## Is NAT Still Relevant with IPv6?

### The short answer: no, but translation didn't exactly disappear...

- IPv6 was explicitly designed to eliminate the need for NAT
- with 2¹²⁸ addresses, every device can have its own globally unique, publicly routable address
- No address sharing = no NAT required for connectivity
- ...but while IPv4 is still around, you'll meet its descendants constantly

First, decoding the names. **The digits are the IP versions on each side of the translator**:

- **NAT44** = IPv4 in, IPv4 out. This is "NAT" as everyone means it casually, and it's whta we talked about last time: your home router sharing one public IPv4 among your devices. Nobody called it "NAT44" until other combinations existed.
- **NAT64** = IPv6 in, IPv4 out
- **NAT66** = IPv6 in, IPv6 out
- **464XLAT** = IPv4 → IPv6 → IPv4, translated twice, which is as silly as it sounds and also genuinely useful
- once you see the pattern, CGNAT's other name gives itself away: **NAT444**, because a packet crosses three IPv4 realms (your LAN → the ISP's internal range → the real internet)

| NAT | What it does | Where it's seen |
|---|---|---|
| [CGNAT](https://en.wikipedia.org/wiki/Carrier-grade_NAT) | ISP NATs *many customers* behind one public IPv4, NAT on top of your home NAT | home broadband, especially newer/smaller ISPs |
| [NAT64](https://en.wikipedia.org/wiki/NAT64) + DNS64 | lets an **IPv6-only** client reach IPv4-only servers; DNS64 fakes an `AAAA` record and NAT64 translates the packets | mobile carriers (T-Mobile and others run IPv6-only) |
| [464XLAT](https://en.wikipedia.org/wiki/464XLAT) | adds a client-side shim so apps that hardcode IPv4 still work on an IPv6-only network | most mobile phones |

- so your phone is quite likely IPv6-only at the network layer, invisibly translating for you
- practical warning: **if an app ever hardcodes IPv4 literals or assumes a 4-byte address, it may already be broken on mobile.** Use hostnames, not bare addresses.

### And NAT66 / NPTv6 exist for IPv6-to-IPv6

**Expectations check: this part is more academic than practical.**

IPv4 NAT is everywhere. It's in every house, every coffee shop, every office. IPv6 NAT is genuinely rare, and you very likely have none of it at home. Some of you will go an entire career without configuring it.

- **home routers don't do it, and mostly can't.** Your ISP gives your router a prefix, the router hands it out to your devices, and if that prefix ever changes your devices renumber themselves automatically within minutes. Nothing in a house refers to a fixed address, so there's nothing to protect and no reason to translate.
- **the IPv6-era translation you actually pass through is somebody else's**, up at the ISP or mobile carrier (the CGNAT and NAT64 from the table above), not something running in your home.
- **NPTv6 and NAT66 are a mid-sized-organization thing**, and even there they're a debated choice rather than standard practice.

So why cover it at all? Three reasons. You'll run across the names in router documentation and config options and wonder what you're missing. The reasons IPv6 *doesn't* need NAT are a tidy summary of what IPv6 actually fixed. And there's one place you can meet NAT66 without leaving your desk, which we'll do at the end of this section.

With that said, two different things that often get lumped together:

- **[NPTv6](https://www.rfc-editor.org/rfc/rfc6296)** (Network Prefix Translation) exists to solve one problem: **changing ISPs without renumbering every machine you own**
    - your ISP hands you a prefix, so every address on your network starts with it:

    ```
    2001:db8:1111:0001::50    your web server
    2001:db8:1111:0001::51    your database
             ^^^^
             your ISP's prefix
    ```

    - switch ISPs and you get a different prefix, so *every* address changes. Every firewall rule, config file, DNS record, and wiki page that mentioned them is now wrong.
    - NPTv6 lets you number your internal network once using a private prefix that's yours, and the router rewrites just the front part of the address on the way out:

    ```
    inside:   fd00:dead:beef:0001::50
    outside:  2001:db8:1111:0001::50
              ^^^^^^^^^^^^^^ only this part gets swapped
    ```

    - that `fd00:` inside address is a **ULA**, a *Unique Local Address*. It's the `fc00::/7` row from the special addresses table above, and it's the direct equivalent of `10.x.x.x` or `192.168.x.x` in IPv4: yours to use, meaningful only on your own network, and not routable on the public internet.
        - you make one up rather than being assigned one. [RFC 4193](https://www.rfc-editor.org/rfc/rfc4193) says to generate the middle part randomly, so that if your network ever merges with another one (company acquisition, VPN link) the odds of a collision are tiny. This is a direct lesson from how often two companies both picked `192.168.1.0/24` and then had to merge.

    - change ISPs, update one rule on the router, and nothing inside your network moves
    - the useful way to think about it: this is a **rename, not a shared mailbox**
        - home NAT crams every device behind one address, so the router has to keep notes about who asked for what
        - NPTv6 keeps one outside address per inside machine, and only the "street name" changes. The house number stays the same, so there are no notes to keep, and the swap works just as well for traffic coming *in*.
    - that's what people mean by the jargon: **stateless** (no notes), **1:1** (one address in, one address out), **prefix only** (just the front part)
    - and it's why NPTv6 avoids most of what makes NAT44 painful (the "side effects of NATing" list from IPv4 last time):
        - **connections work in both directions.** An outside machine can start a conversation with an inside one. The router can work out the address by itself, so it doesn't need someone inside to have gone out first.
        - **peer-to-peer just works**, with none of the STUN/TURN/ICE gymnastics (also from IPv4)
        - **nothing can fill up or get lost.** There's no table of notes to run out of room, time out at an awkward moment, or vanish when the router reboots in the middle of your download.
    - it's not completely free of sin though: anything that writes an address *inside* the message rather than on the envelope (the old FTP and SIP problem) still breaks, because the router only rewrites the envelope
- **NAT66** is actual stateful, many-to-one IPv6 NAT. It's NAT44 with the numbers changed, and it inherits every one of NAT44's side effects.
    - the usual reasons are habit rather than need:
        - **Security habit**: some admins insist on NAT as a security boundary (even though it isn't one)
        - **Legacy policy**: corporate policy was written assuming NAT exists

### Demo: you can run NAT66 on your own laptop

Containers are the one place a normal developer bumps into IPv6 NAT. Podman will do it for you, on RHEL, rootless, in about thirty seconds.

It's **off by default**. The stock network is IPv4-only:

```
$ podman network inspect podman | grep ipv6
     "ipv6_enabled": false,
```

But ask for IPv6 and you get it, along with NAT66 you didn't ask for:

```
$ podman network create --ipv6 v6test
$ podman run -d --name v6c --network v6test registry.access.redhat.com/ubi9/ubi sleep 300
```

Look at the address the container got (`/proc/net/if_inet6` because the UBI image has no `ip` command):

```
$ podman exec v6c cat /proc/net/if_inet6
fe800000000000000cd6b2fffe7935d6 02 40 20 80     eth0
fda3c2b8e3f8df6f0000000000000002 02 40 00 80     eth0
```

That file is raw, so expanding it: the container has `fe80::cd6:b2ff:fe79:35d6` (link-local) and `fda3:c2b8:e3f8:df6f::2` (its real address).

Two things to notice:

- that second address is a **ULA** (the private `fd00::/8` range described above), *not* a slice of your actual routable prefix. Podman gives containers private addresses and then translates, exactly like IPv4. And the random middle part is RFC 4193 behaving as designed, which is why you get a different prefix every time you create a network.
- the link-local is **EUI-64 derived**. See the `ff:fe` sitting in the middle? Work backwards and you get MAC `0e:d6:b2:79:35:d6`. Your host stopped doing this years ago (see the privacy section below), but containers still do it the old way.

Now the NAT itself. Rootless containers put their rules in a private network namespace, so looking at the host's ruleset shows you nothing. You have to go inside:

```
$ podman unshare --rootless-netns nft list ruleset | grep -iE 'masquerade|fd'
        ip6 saddr fd21:d48f:267b:24f::/64 accept
        ip6 saddr fd21:d48f:267b:24f::/64 jump nv_16846504_fd21-d48f-267b-24f--_nm64
        ip daddr != 224.0.0.0/4 masquerade
    chain nv_16846504_fd21-d48f-267b-24f--_nm64 {
        ip6 daddr fd21:d48f:267b:24f::/64 accept
        ip6 daddr != ::/8 masquerade
```

**`masquerade` is just what the firewall calls NAT.** Specifically it's the many-to-one kind this document has been calling NAT44: rewrite the source address to whatever the outgoing interface happens to be using, and keep notes so the replies find their way home. The name comes from the packets going out in disguise. It's the one word to look for when you want to know whether a Linux box is doing NAT, and you'll see it in `nft` and `iptables` rules alike.

So, reading those rules: traffic from the container's ULA subnet gets sent to a chain whose last line masquerades anything not staying inside that subnet. That's NAT66, full stop.

And notice the IPv4 rule `ip daddr != 224.0.0.0/4 masquerade` right above it (the exclusion is just "don't translate multicast"). NAT44 and NAT66, running side by side for the same container.

Proof it's actually translating, asking a web service what address it sees us coming from:

```
$ podman exec v6c curl -6 -s https://ifconfig.co
2605:a601:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx
```

The container's source was `fd21:...` and the internet saw a global `2605:...`. Classic NAT, in IPv6.

A wrinkle if you're running RHEL in a VM, which several of you are. That address may not even be the VM's. If the VM uses "shared" networking rather than bridged, the hypervisor is doing a *second* masquerade on the way out, and the address the internet sees belongs to your laptop. Checking the host confirmed exactly that in my case: the container's packet was translated by netavark inside the VM, then translated again by macOS, before leaving as my Mac's address.

That's NAT66 twice in a row, inside a protocol specifically designed so you'd never need it once. Nobody planned this. It's just what you get when every layer independently decides private addresses plus translation is the safe default.

Clean up:

```
$ podman rm -f v6c && podman network rm v6test
```

If `curl -6` fails for you instead, that's informative too, not a broken demo. It means something between you and the internet has no IPv6 at all, which is still true for plenty of networks and VM configurations. Try it again on a network you know has IPv6, or just watch mine.

The takeaway isn't "NAT66 is common." It's that container networking recreated the IPv4 private-address-plus-translation pattern inside IPv6, because it's familiar and because handing containers real routable addresses means dealing with a prefix you don't control. Old habits are sticky, which is a decent summary of IPv6 adoption generally.

### NAT was always just security theater, not real security

- NAT's "firewall effect" is a side effect, not a real security mechanism
    - stateful firewalls provide the same inbound-connection blocking *without* NAT
- IPv6 networks should use a stateful firewall to block unsolicited inbound connections
    - this is cleaner because you get the security *behavior* without the connectivity-breaking side effects
- the IETF's position, if you want to read the primary sources:
    - [RFC 4864 - Local Network Protection for IPv6](https://www.rfc-editor.org/rfc/rfc4864) walks through every benefit people attribute to NAT and shows how to get it in IPv6 *without* NAT. This is the real "don't do this" document.
    - [RFC 5902 - IAB Thoughts on IPv6 NAT](https://www.rfc-editor.org/rfc/rfc5902) more even-handed than you'd expect; worth a read precisely because it takes the pro-NAT arguments seriously before answering them
        - (note this one is from the IAB, the Internet *Architecture* Board, and it's Informational, not an IETF standard)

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
    - this is enabled by default on modern OSes (macOS, Windows, most Linux distros)
- Modern devices often have **two** IPv6 addresses simultaneously:
    - a **stable** address (used for *incoming* connections, like a server)
    - a **temporary** address (used for *outgoing* connections; rotates frequently)
    - you can see both with `ip -6 addr` on Linux (look for the `temporary` flag) or `ifconfig` on macOS (look for `secured` / `temporary`)
- the "stable" one is no longer MAC-derived either on current systems
    - [RFC 7217](https://www.rfc-editor.org/rfc/rfc7217) generates it by hashing the network prefix together with a secret key the device keeps
    - result: stable *per network* (so inbound connections and your own firewall rules keep working), but completely different on the next network you join; nothing follows you around
    - this is why the IPv6 addresses in `ip addr` look like random hex these days instead of containing a recognizable `ff:fe` in the middle, which was the giveaway for EUI-64

### Remaining privacy considerations

- even with rotating addresses, the **network prefix** (first 64 bits) reveals your network/ISP/location
- privacy extensions help against *tracking across networks* but not against the network you're on right now
- IPv6 privacy is roughly equivalent to IPv4 + NAT in terms of anonymity... not better, not catastrophically worse
- for serious privacy, there are other protocols... (maybe tor?)
