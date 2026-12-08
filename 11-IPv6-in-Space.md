## IPv6 in Space? (Satellites, Probes, Martian Rovers, oh my!)

- IPv6 advocates in the late 90s/early 2000s liked to say there are enough addresses for every grain of sand, every device on Earth, and beyond
- This was just building good PR to get people interested in IPv6, never an actual plan
- Deep space communication uses completely different protocols designed for distance and signal quality problems of space

### Why TCP/IP doesn't work in deep space

- **Latency**: always remember the speed of light speed limit
    - Earth to Mars: 3 to 22 minutes *one way* depending on orbital positions
    - TCP's three-way handshake alone would take 6 to 44 minutes to establish a connection
    - TCP's acknowledgment-based flow control falls apart; the sender would sit idle for tens of minutes waiting for ACKs
- **Disruption**: spacecraft pass behind planets, enter sleep modes, lose signal
    - TCP connections time out; there's no path for hours at a time
    - packets literally cannot "find their own way through the network" when there is no continuous network

Voyager 1 recently reached one light-day distance from Earth (25.9 billion km or 16.1 billion miles). A TCP handshake would take *two days* to establish a connection. It still sending data home (sometimes) at about 160 bits per second using protocols designed in the 1970s.

### What NASA actually uses

[Vint Cerf](https://en.wikipedia.org/wiki/Vint_Cerf) is one of the two people credited with inventing TCP/IP, widely considered a "father of the internet." He joined NASA/JPL to help define the [Interplanetary internet](https://en.wikipedia.org/wiki/Interplanetary_internet) for extra-terrestrial communication which includes... 

- [Delay/Disruption-Tolerant Networking (DTN)](https://en.wikipedia.org/wiki/Delay-tolerant_networking)
    - designed for extreme latency, intermittent connectivity, and high error rates
    - uses a "store and forward" model: nodes store data until they have a working link to the next hop
    - the key protocol is [Bundle Protocol (BP)](https://en.wikipedia.org/wiki/Delay-tolerant_networking#Bundle_protocols)
    - NASA has been testing and deploying DTN since ~2008
- [Reed–Solomon error correction codes](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction)
    - which is also used in CDs, DVDs, Blu-ray discs, QR codes, RAID 6, Digital Video Broadcasting (DVB) standards, and more
    - the Voyager program uses bothe Reed-Solomon and [concatenated error correction codes](https://en.wikipedia.org/wiki/Concatenated_error_correction_code)
    - approximately half (slightly more than half!) of a transmission from Voyager is coded for redundancy and error-correction

The current Mars rovers Curiosity and Perseverance communicate to Mars orbiters (short windows when the orbiter passes overhead, maybe 8 minutes per day) and then the orbiter to Earth to the [Deep Space Network](https://en.wikipedia.org/wiki/NASA_Deep_Space_Network) (ground stations, NASA's global antenna array).

- the rover stores data onboard, waits for an orbiter to pass overhead, then bursts it up; the orbiter does the same toward Earth
- this is DTN's "store-and-forward"
- the whole path is managed by DTN-aware systems, not standard IP routing

The International Space Station has been running Bundle Protocol for file transfers since ~2016; astronauts use DTN software right now

Satellites in low Earth orbit like Starlink *do* use IP (and IPv6 in some implementations)

- latency is only ~20ms, within the range where TCP/IP works fine
- "satellite internet" in LEO is basically just wireless networking at high altitude, not deep space

### So does IPv6 reach space at all?

- Kind of, for LEO satellites, yes
- For deep space probes, rovers, and interplanetary communication: **DTN**, not IPv6
- IPv6's address space was never the limiting factor for space; the latency and reliability problems are
- The person who invented the internet had to admit it doesn't work past a certain distance, and had to build something new

---

## Next session ideas?

- Practical networking tools: `ip addr`, `ping`, `traceroute`/`tracepath`, `ss`/`netstat`, `dig`/`nslookup`
- Public-key cryptography deep dive
    - Why are primes special and how are they used?
    - How are keys exchanged securely (Diffie-Hellman)?
    - How is "signing" different from encrypting?
- DNS in depth: how does resolution actually work, what is a resolver, what is DNSSEC?
- VPNs: how do they actually work at the packet level?
