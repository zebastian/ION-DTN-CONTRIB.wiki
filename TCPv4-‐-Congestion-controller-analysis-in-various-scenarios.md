tcpv4cla's `-G` sets the Linux TCP congestion control of its sessions. This page measures the 17 controllers of a stock Ubuntu 24.04 kernel over six emulated space links, as input for documenting `-G` in ION's TCPCLv4 convergence layer ([nasa-jpl/ION-DTN#152](https://github.com/nasa-jpl/ION-DTN/pull/152)).

It replaces the tables posted in that pull request on 2026-12-04. Those used netem with independent per-packet loss on a symmetric 20 Mbit/s link. Space links lose packets in fades instead, step their rate down in rain, and have a much narrower return direction, and the links here model that.

Measured on 2026-12-08 with [ION-DTN-CONTRIB at 0315480](https://github.com/zebastian/ION-DTN-CONTRIB/tree/031548011ff5728c213728c7083bef6c5054cf3d), Linux 6.8 (BBR v1). See [Reproducing](#reproducing).

## Summary

- **bbr is the only controller that does well on every link.** On each link it reaches at least 82% of the best controller's throughput there. It is far ahead on the optical LEO downlink with frequent short fades (37% of the rate, against 4% for cubic) and second under scintillation at GEO distance (66%, against 76% for hybla).
- **cubic, the Linux default,** matches the others on clean links and on the GEO link that steps its rate down in rain (78%). Short, frequent fades take almost all of its throughput: 4% on `leo-opt`, where one run delivered only 59% of the bundles in 90 s. Under scintillation at GEO distance it gets 33%.
- **hybla is the best at GEO distance** (80% and 76%), but among the worst on `leo-opt` (3%).
- **At lunar distance all but four are between 29 and 39%.** The 2.6 s round trip, outages of 3 s in both directions and the session set-up (first bundle after 17.6 s) limit every controller.
- **nv, cdg and westwood fall far behind on most links;** vegas, also delay-based like nv and cdg, on `geo-ka` and `geo-scint`. None of them is the best choice for any link here.

### For the documentation of `-G`

| `-G` | suits |
|---|---|
| `bbr` | any of these links; the most robust choice where the kernel has it (`modprobe tcp_bbr`) |
| system default (`cubic`) | clean links, and links whose rate steps down with adaptive coding and modulation; not links with frequent fades or scintillation |
| `hybla` | a dedicated link at GEO distance with fades; not short links with frequent fades. It grows its window as if the round trip were 25 ms, so it takes more than its share of a shared link |
| `vegas`, `nv`, `cdg`, `westwood` | none of these links |

## Results

Throughput as a share of the data direction's rate, the median of three seeds. In parentheses: the share of the bundles delivered by the deadline, in the worst of the three runs, when it is below 100%; throughput then counts what arrived by the deadline. Rows are ordered by the worst ratio, over the six links, to the best controller on each link.

| `-G` | `leo-s` | `leo-opt` | `geo-ka` | `geo-scint` | `lunar` | `isl` |
|---|--:|--:|--:|--:|--:|--:|
| bbr | 86% | 37% | 73% | 66% | 32% | 89% |
| bic | 89% | 19% | 78% | 23% | 36% | 88% |
| illinois | 89% | 23% | 78% | 22% (87%) | 35% (99%) | 88% |
| veno | 85% | 7% | 78% | 13% (42%) | 34% (68%) | 89% |
| yeah | 88% | 14% | 77% | 12% (52%) | 39% | 89% |
| scalable | 89% | 16% | 77% | 11% (53%) | 35% | 88% |
| westwood | 86% | 4% (74%) | 30% | 8% (34%) | 13% (26%) | 82% |
| htcp | 88% | 4% (57%) | 76% | 58% | 33% | 88% |
| cubic | 88% | 4% (59%) | 78% | 33% | 30% (99%) | 88% |
| lp | 87% | 5% (84%) | 78% | 7% (27%) | 14% (58%) | 89% |
| reno | 88% | 5% (81%) | 78% | 7% (30%) | 35% (64%) | 89% |
| hybla | 87% | 3% (54%) | 80% | 76% | 29% | 88% |
| dctcp | 87% | 5% (84%) | 78% | 6% (28%) | 34% (63%) | 89% |
| vegas | 82% | 4% (60%) | 67% | 6% (26%) | 33% (59%) | 85% |
| highspeed | 87% | 3% (53%) | 78% | 5% (23%) | 34% (65%) | 88% |
| nv | 78% | 1% (13%) | 19% | 3% (5%) | 3% (7%) | 54% |
| cdg | 82% | 5% (73%) | 12% (67%) | 4% (22%) | 1% (2%) | 83% |

The range over the three seeds, in % of the rate:

| `-G` | `leo-s` | `leo-opt` | `geo-ka` | `geo-scint` | `lunar` | `isl` |
|---|--:|--:|--:|--:|--:|--:|
| bbr | 84-88 | 37-44 | 70-73 | 59-70 | 24-34 | 83-90 |
| bic | 86-89 | 14-21 | 74-78 | 20-77 | 31-41 | 87-91 |
| illinois | 89-90 | 19-34 | 74-78 | 15-77 | 14-40 | 87-91 |
| veno | 85-88 | 6-8 | 74-78 | 7-77 | 10-38 | 88-92 |
| yeah | 84-88 | 13-15 | 61-78 | 9-77 | 32-39 | 87-92 |
| scalable | 85-89 | 13-17 | 74-78 | 9-77 | 32-41 | 88-91 |
| westwood | 84-87 | 4-5 | 28-32 | 6-23 | 4-23 | 77-84 |
| htcp | 86-90 | 3-4 | 74-78 | 34-77 | 32-34 | 87-92 |
| cubic | 87-89 | 3-4 | 74-78 | 23-77 | 14-40 | 88-91 |
| lp | 86-88 | 5-5 | 74-78 | 5-77 | 8-39 | 87-91 |
| reno | 86-88 | 5-5 | 74-78 | 5-77 | 9-39 | 88-91 |
| hybla | 84-88 | 3-3 | 76-81 | 63-80 | 24-34 | 86-91 |
| dctcp | 86-88 | 5-5 | 74-78 | 5-77 | 9-39 | 88-91 |
| vegas | 82-84 | 4-5 | 66-75 | 5-13 | 9-39 | 84-91 |
| highspeed | 86-88 | 3-4 | 74-78 | 4-77 | 10-39 | 87-91 |
| nv | 71-82 | 1-1 | 19-19 | 1-10 | 1-4 | 41-59 |
| cdg | 81-82 | 4-5 | 12-20 | 4-4 | 0-1 | 73-83 |

### Link by link

- **`leo-s`, `isl`:** a draw, 82 to 89%, except nv (78% and 54%). At a short round trip, fades of 0.1 s and 1 s cost little.
- **`leo-opt`:** separates the controllers most. Fades of 5 ms every 45 ms in the data direction read as congestion to a loss-based controller, which then cuts its window about 20 times a second. bbr keeps 37% of 100 Mbit/s, illinois 23%, bic 19%, scalable 16% and yeah 14%. All others stay at or below 7%, and most of them don't deliver all 1000 bundles within 90 s.
- **`geo-ka`:** the fades lose nothing, but the rate drops to a quarter. The loss-based controllers get 76 to 80% and bbr 73%. The delay-based ones take the queue that builds in a fade for congestion: vegas 67%, nv 19%, cdg 12%. westwood gets 30%.
- **`geo-scint`:** the widest spread between seeds. With seed 3 (the data direction faded 4.9% of the time) every loss-based controller but westwood gets 77 to 80%. With seeds 1 and 2 (6.3% and 9.2%) most get 4 to 34%. bbr (59 to 70%) and hybla (63 to 80%) hold up with every seed.
- **`lunar`:** with few fades (seeds 1 and 3), most loss-based controllers get 30 to 41% and bbr and hybla 24 to 34%. With more (seed 2, 12% of the time faded), cubic, reno and most others fall to 8 to 14%, while bbr, hybla, bic, htcp, scalable and yeah stay at 29 to 36%. The session set-up takes 17.6 s before the first bundle (median), 41 to 52 s with cdg.

Each seed gives every controller the same fades, as linkimpair draws them from the seed and the time since it started; the share of the time faded differs a little between controllers only because their runs last different times.

## The links

| link | one-way delay | data / return rate | loss outside fades, data / return | fades | in a fade | bundles of 64 KiB | deadline |
|---|---|---|---|---|---|--:|--:|
| `leo-s` | 5 ms | 2 Mbit/s / 64 kbit/s | 0.01% / 0.1% | 0.1 s, lognormal, about every 2 s | both directions lose all | 150 | 120 s |
| `leo-opt` | 5 ms | 100 Mbit/s / 1 Mbit/s | 0 / 0.01% | 5 ms, about every 45 ms (10% of the time) | the data direction loses all | 1000 | 90 s |
| `geo-ka` | 270 ms | 20 Mbit/s / 2 Mbit/s | 0.001% / 0.001% | 4 s, about every 40 s | both directions at a quarter of their rates | 1000 | 150 s |
| `geo-scint` | 270 ms | 5 Mbit/s / 512 kbit/s | 0.01% / 0.01% | 0.36 s, lognormal, about every 5 s | both directions lose all | 200 | 120 s |
| `lunar` | 1300 ms | 10 Mbit/s / 256 kbit/s | 0.001% / 0.001% | 3 s, about every 60 s | both directions lose all | 500 | 180 s |
| `isl` | 15 ms | 100 Mbit/s / 100 Mbit/s | 0.00001% / 0.00001% | 1 s, about every 20 s | both directions lose all | 4000 | 120 s |

`leo-s` is a CubeSat's S-band downlink and narrow uplink; `leo-opt` an optical downlink with turbulence fades and an RF uplink; `geo-ka` a GEO relay at Ka band in rain with adaptive coding and modulation; `geo-scint` GEO at L or S band in an equatorial scintillation event; `lunar` a ground station and a lunar orbiter with reacquisition outages; `isl` an optical link between LEO satellites with handovers. The [linkbench README](https://github.com/zebastian/ION-DTN-CONTRIB/blob/031548011ff5728c213728c7083bef6c5054cf3d/misc/linkbench/README.md#the-links) gives the sources for each number. Rates are scaled to what a loopback carries one packet at a time.

Each direction has a drop-tail queue of its one-way delay plus 100 ms at its rate, and 1000 packets at least. Fades without a lognormal spread have exponential lengths; between fades the time is exponential. A fade in both directions is placed at the data's receiving end, so the data meets it on arrival and the acknowledgements as they leave.

## How it was measured

- [`misc/linkbench/bench-links`](https://github.com/zebastian/ION-DTN-CONTRIB/blob/031548011ff5728c213728c7083bef6c5054cf3d/misc/linkbench/bench-links) starts two ION nodes on the loopback. `bpdriver` on node 1 sends the bundles to `bpcounter` on node 2 over tcpv4cla.
- [`misc/linkimpair`](https://github.com/zebastian/ION-DTN-CONTRIB/tree/031548011ff5728c213728c7083bef6c5054cf3d/misc/linkimpair) gives each direction its rate, queue, delay, loss and fades, from NFQUEUE at ingress. netem is not used.
- Throughput is the payload delivered, divided by the time from bpdriver's start to the last bundle, or to the deadline. bpdriver starts 3 s after both CLAs run, so at GEO and lunar distance the time includes most of the session set-up.
- tcpv4cla runs with TLS (a self-signed P-256 certificate, `-n`), `-W 1000:8388608` and `-G <controller>`. Both ends use the same controller.
- `tcp_rmem` and `tcp_wmem` go up to 32 MiB. The loopback has MTU 1500 and `gso_max_segs 1`, so each TCP segment is one packet, as a radio link would carry it.
- Each run has private user, PID, network, IPC and mount namespaces. 12 runs go at once, so 306 runs (17 controllers, 6 links, 3 seeds) take about 45 minutes.
- No run lost a packet on its way to linkimpair (`nfq_drops` 0 throughout).

## Reproducing

### Host

| | |
|---|---|
| CPU | AMD Ryzen 9 3900X, 12 cores, 24 threads |
| RAM | 32 GB |
| OS | Ubuntu 24.04.1 LTS, kernel 6.8.0-151-generic (BBR v1) |
| ION | ION 4.2.0 (`ION-OPEN-SOURCE-4.2.0`), installed in `/usr/local` |
| ION-DTN-CONTRIB | `integration` at `031548011ff5728c213728c7083bef6c5054cf3d` |
| OpenSSL | 3.0.13 (Ubuntu package `libssl3t64`) |
| libnetfilter_queue | 1.0.5 |
| iptables | 1.8.10 (nf_tables) |
| util-linux (`unshare`) | 2.39.3 |

### Prerequisites

Root inside a user namespace cannot load kernel modules, so the queue target and every controller must be loaded on the host first:

```sh
sudo modprobe -a nfnetlink_queue xt_NFQUEUE tcp_bbr tcp_bic tcp_cdg \
    tcp_dctcp tcp_highspeed tcp_htcp tcp_hybla tcp_illinois tcp_lp tcp_nv \
    tcp_scalable tcp_vegas tcp_veno tcp_westwood tcp_yeah
cat /proc/sys/net/ipv4/tcp_available_congestion_control
```

bench-links needs unprivileged user namespaces with capabilities inside them. Ubuntu 24.04 restricts these by default; this host runs with:

```sh
sudo sysctl kernel.apparmor_restrict_unprivileged_userns=0
```

ION 4.2 must be installed (`bpdriver`, `bpcounter`, `ionadmin`, `bpadmin` in `PATH`), with the build dependencies of tcpv4cla and linkimpair: `./install-deps.sh CLA_TCPV4` in the CONTRIB root and `misc/linkimpair/install-deps.sh`.

### Build and run

```sh
git clone https://github.com/zebastian/ION-DTN-CONTRIB.git
cd ION-DTN-CONTRIB
git checkout 031548011ff5728c213728c7083bef6c5054cf3d
autoreconf -fi
./configure --enable-cla-tcpv4 CFLAGS='-g -O2 -Wall -Wextra'
make
make -C misc/linkimpair
make -C misc/linkimpair check    # optional, about 35 s
BENCH_CLAS=tcpv4 \
BENCH_CCS='reno cubic bbr bic cdg dctcp highspeed htcp hybla illinois lp nv scalable vegas veno westwood yeah' \
BENCH_RESULTS="$PWD/results-cc.csv" \
misc/linkbench/bench-links
```

bench-links finds tcpv4cla in the build tree. It prints a line per run, then the medians, and writes a row per run to `BENCH_RESULTS`. It exits with 1 when any run did not deliver every bundle by its deadline, which several controllers here don't. The measured build also had `--enable-cla-quic --enable-cla-qbcl --disable-app-bpsh`, which does not change tcpv4cla. A subset is quicker: name links as arguments (`bench-links leo-opt geo-scint`), and set `BENCH_SEEDS` or `BENCH_JOBS`.

## Raw data

One row per run. The columns are described in the header of [bench-links](https://github.com/zebastian/ION-DTN-CONTRIB/blob/031548011ff5728c213728c7083bef6c5054cf3d/misc/linkbench/bench-links#L47-L61): `mbps` is the payload throughput, `link_mbps` the data direction's rate, `fade_pct` the share of the run the data direction was faded, `lost_pct` the share of its packets lost, `rev_bytes` the IP octets of the return direction.

<details>
<summary>results-cc.csv (306 runs)</summary>

```csv
link,cla,cc,seed,bundles,received,first_s,done_s,mbps,link_mbps,fwd_pkts,fwd_drops,rev_pkts,rev_bytes,fades,fade_pct,lost_pct,nfq_drops
lunar,tcpv4,bic,1,500,500,17.59,63.46,4.131,10,25180,0,13864,802038,1,3.77,8.78,0
lunar,tcpv4,cubic,1,500,500,17.59,66.20,3.960,10,26106,0,14654,852959,1,3.62,8.45,0
lunar,tcpv4,bic,2,500,500,17.59,73.04,3.589,10,24239,5294,15397,1325222,2,2.25,3.12,0
lunar,tcpv4,bbr,3,500,500,17.75,78.12,3.356,10,24112,4225,15611,1319928,1,1.03,0.00,0
lunar,tcpv4,bbr,2,500,500,17.74,82.19,3.189,10,25597,4059,17731,1465502,2,2.02,3.99,0
lunar,tcpv4,bic,3,500,500,17.59,83.57,3.137,10,26302,5565,17093,1444372,1,0.97,2.56,0
lunar,tcpv4,cubic,3,500,500,17.59,86.27,3.039,10,25243,2088,16290,1375724,1,0.94,1.97,0
lunar,tcpv4,bbr,1,500,500,19.90,109.65,2.391,10,24001,4337,14645,1352452,2,2.61,2.84,0
lunar,tcpv4,highspeed,1,500,500,17.59,67.64,3.875,10,26136,349,14406,890374,1,3.60,8.46,0
lunar,tcpv4,dctcp,3,500,500,17.59,76.44,3.429,10,24888,2816,16833,1352548,1,1.07,2.61,0
lunar,tcpv4,highspeed,3,500,500,17.59,77.36,3.389,10,24755,2459,16704,1424253,1,1.05,2.65,0
lunar,tcpv4,hybla,3,500,500,14.97,76.79,3.414,10,25009,7185,16536,1448951,1,1.06,3.17,0
lunar,tcpv4,cdg,3,500,28,41.10,179.35,0.082,10,1354,0,752,42281,1,0.47,0.00,0
lunar,tcpv4,cubic,2,500,494,17.59,179.69,1.441,10,24252,3077,15294,1298864,6,12.27,4.91,0
lunar,tcpv4,cdg,1,500,20,52.07,179.76,0.058,10,1021,0,617,34708,3,2.69,3.82,0
lunar,tcpv4,cdg,2,500,8,41.10,179.65,0.023,10,444,0,254,15409,6,12.27,11.49,0
lunar,tcpv4,hybla,1,500,500,14.97,108.20,2.423,10,25643,6564,17059,1544275,2,2.67,4.38,0
lunar,tcpv4,dctcp,1,500,500,17.59,67.90,3.861,10,26110,357,14296,884919,1,3.59,8.47,0
lunar,tcpv4,lp,1,500,500,17.59,67.94,3.859,10,26093,345,14270,882492,1,3.59,8.47,0
lunar,tcpv4,illinois,3,500,500,17.59,75.26,3.483,10,24833,3744,16845,1390130,1,1.08,2.82,0
lunar,tcpv4,reno,3,500,500,17.59,75.14,3.489,10,24850,2643,16728,1328750,1,1.08,2.65,0
lunar,tcpv4,reno,1,500,500,17.59,66.87,3.920,10,25152,272,14158,871399,1,3.63,8.79,0
lunar,tcpv4,illinois,1,500,500,17.59,65.58,3.997,10,26457,346,14463,894120,1,3.71,8.36,0
lunar,tcpv4,highspeed,2,500,327,17.59,179.89,0.953,10,16094,0,9288,536474,6,12.33,6.38,0
lunar,tcpv4,htcp,1,500,500,17.59,77.25,3.393,10,27578,298,15853,994179,2,3.66,9.23,0
lunar,tcpv4,htcp,3,500,500,17.59,78.96,3.320,10,25527,3679,17574,1395663,1,1.03,2.45,0
lunar,tcpv4,htcp,2,500,500,17.59,81.42,3.220,10,23731,0,14013,810184,2,2.06,3.17,0
lunar,tcpv4,dctcp,2,500,315,17.59,179.78,0.919,10,15452,0,9127,531964,6,12.34,6.17,0
lunar,tcpv4,hybla,2,500,500,14.97,90.97,2.882,10,24623,5567,15549,1354202,2,1.85,3.06,0
lunar,tcpv4,vegas,1,500,500,17.59,66.63,3.934,10,25037,345,13890,859720,1,3.65,8.83,0
lunar,tcpv4,scalable,3,500,500,17.59,75.95,3.452,10,24730,4821,15819,1372084,1,1.07,1.42,0
lunar,tcpv4,scalable,1,500,500,17.59,64.66,4.054,10,27249,349,14987,927243,1,3.75,8.12,0
geo-ka,tcpv4,bbr,1,1000,1000,2.50,37.60,13.942,20,45967,2076,25392,1541566,1,8.12,0.00,0
lunar,tcpv4,lp,3,500,474,22.79,180.21,1.379,10,22247,3441,13952,1120878,1,0.47,0.00,0
geo-ka,tcpv4,dctcp,1,1000,1000,2.50,35.44,14.795,20,45944,1941,25515,1526423,1,8.56,0.00,0
lunar,tcpv4,westwood,3,500,500,17.59,115.48,2.270,10,24757,2286,15665,1184051,1,0.72,2.65,0
lunar,tcpv4,yeah,3,500,500,17.59,67.20,3.901,10,24640,5109,15628,1334687,1,1.20,1.42,0
lunar,tcpv4,yeah,1,500,500,17.59,66.84,3.922,10,28585,345,15764,1018882,1,3.63,7.74,0
geo-ka,tcpv4,illinois,1,1000,1000,2.50,35.51,14.765,20,45964,2663,25973,1586367,1,8.53,0.00,0
geo-ka,tcpv4,cubic,3,1000,1000,2.50,33.68,15.569,20,45933,344,24690,1486616,1,2.96,0.00,0
lunar,tcpv4,vegas,3,500,500,17.59,78.66,3.332,10,24662,3916,17101,1335052,1,1.04,2.82,0
lunar,tcpv4,westwood,1,500,452,17.59,180.01,1.316,10,24643,343,14282,907746,3,2.71,10.02,0
geo-ka,tcpv4,cubic,1,1000,1000,2.50,35.44,14.794,20,45913,650,25057,1484793,1,8.56,0.00,0
lunar,tcpv4,lp,2,500,290,17.59,179.20,0.848,10,14256,0,8312,482230,6,12.38,6.16,0
lunar,tcpv4,nv,1,500,94,17.59,180.10,0.274,10,4529,0,2448,136796,3,2.71,3.97,0
lunar,tcpv4,nv,3,500,137,17.59,179.29,0.401,10,6391,0,3445,191015,1,0.47,0.00,0
geo-ka,tcpv4,scalable,1,1000,1000,2.50,35.44,14.793,20,46129,6161,27952,1945496,1,8.53,0.00,0
lunar,tcpv4,nv,2,500,34,17.59,179.76,0.099,10,1752,0,934,53689,6,12.34,8.90,0
lunar,tcpv4,illinois,2,500,494,17.59,180.00,1.439,10,23786,0,13395,767222,6,12.32,4.42,0
lunar,tcpv4,reno,2,500,320,17.59,180.20,0.931,10,15778,0,9182,532910,6,12.31,6.45,0
geo-ka,tcpv4,hybla,3,1000,1000,2.50,32.43,16.167,20,46227,13343,30706,2276759,1,3.05,0.00,0
geo-ka,tcpv4,bbr,3,1000,1000,2.50,35.80,14.644,20,45888,1923,25166,1521735,1,2.82,0.00,0
geo-ka,tcpv4,hybla,1,1000,1000,2.50,34.41,15.238,20,46234,13246,30999,2317219,1,8.78,0.00,0
geo-ka,tcpv4,yeah,1,1000,1000,2.50,42.72,12.272,20,46114,6160,27944,1941662,1,7.27,0.00,0
geo-ka,tcpv4,cdg,3,1000,1000,2.50,132.97,3.943,20,45626,0,23989,1328359,2,2.67,0.00,0
geo-ka,tcpv4,reno,3,1000,1000,2.50,33.67,15.569,20,45951,1941,25510,1526078,1,2.96,0.00,0
geo-ka,tcpv4,dctcp,3,1000,1000,2.50,33.67,15.569,20,45951,1941,25507,1525778,1,2.96,0.00,0
geo-ka,tcpv4,reno,1,1000,1000,2.50,35.44,14.794,20,45950,1941,25498,1525418,1,8.52,0.00,0
lunar,tcpv4,veno,1,500,500,17.59,68.09,3.850,10,26273,333,14692,909210,1,3.57,8.42,0
lunar,tcpv4,veno,3,500,500,17.59,76.08,3.446,10,24833,3142,16851,1363215,1,1.07,2.67,0
lunar,tcpv4,scalable,2,500,500,17.59,81.14,3.231,10,23385,0,13503,773524,2,2.07,1.78,0
geo-ka,tcpv4,htcp,3,1000,1000,2.50,33.67,15.569,20,45987,2127,25765,1589547,1,2.96,0.00,0
geo-ka,tcpv4,illinois,3,1000,1000,2.50,33.67,15.570,20,45970,2669,25844,1575792,1,2.96,0.00,0
geo-ka,tcpv4,bic,1,1000,1000,2.50,35.44,14.793,20,46055,4285,26941,1766334,1,8.53,0.00,0
geo-scint,tcpv4,cubic,1,200,200,5.52,62.96,1.665,5,9438,0,5134,287814,12,6.26,2.51,0
geo-ka,tcpv4,bic,3,1000,1000,2.50,33.67,15.569,20,46046,4305,26732,1743659,1,2.96,0.00,0
geo-ka,tcpv4,cdg,1,1000,672,2.50,149.26,2.360,20,30941,0,16242,899357,4,5.67,0.00,0
geo-ka,tcpv4,scalable,3,1000,1000,2.50,33.67,15.569,20,46119,6237,27752,1928414,1,2.96,0.00,0
geo-ka,tcpv4,highspeed,1,1000,1000,2.50,35.44,14.793,20,45975,2140,25764,1573850,1,8.52,0.00,0
geo-scint,tcpv4,hybla,1,200,200,5.47,33.07,3.171,5,10345,62,6216,389386,10,9.03,10.93,0
geo-ka,tcpv4,westwood,3,1000,1000,2.50,88.24,5.942,20,45955,1941,25539,1526096,1,1.24,0.00,0
geo-ka,tcpv4,westwood,1,1000,1000,2.50,81.91,6.401,20,45955,1941,25511,1524649,2,4.62,0.00,0
geo-ka,tcpv4,highspeed,3,1000,1000,2.50,33.67,15.570,20,45967,2178,25634,1558955,1,2.96,0.00,0
lunar,tcpv4,yeah,2,500,500,17.59,81.11,3.232,10,23372,0,13553,776072,2,2.07,1.73,0
lunar,tcpv4,vegas,2,500,294,17.59,180.07,0.856,10,14572,0,8481,493371,6,12.32,6.99,0
geo-ka,tcpv4,htcp,1,1000,1000,2.50,35.44,14.795,20,45986,2675,26130,1608056,1,8.52,0.00,0
geo-ka,tcpv4,yeah,3,1000,1000,2.50,33.87,15.478,20,46109,5601,27413,1876276,1,2.94,0.00,0
lunar,tcpv4,veno,2,500,342,17.59,180.08,0.996,10,16847,0,9603,553832,6,12.32,6.45,0
geo-ka,tcpv4,lp,1,1000,1000,2.50,35.44,14.795,20,45951,1941,25501,1525638,1,8.53,0.00,0
lunar,tcpv4,westwood,2,500,132,17.59,180.02,0.384,10,6487,0,4284,252605,6,12.32,5.73,0
geo-ka,tcpv4,lp,3,1000,1000,2.50,33.67,15.569,20,45949,1941,25503,1525810,1,2.96,0.00,0
geo-ka,tcpv4,cubic,2,1000,1000,2.50,33.68,15.565,20,45897,286,24813,1450623,1,3.01,0.00,0
geo-scint,tcpv4,cubic,3,200,200,2.52,27.20,3.855,5,9567,0,5794,346647,6,4.88,4.03,0
geo-ka,tcpv4,bbr,2,1000,1000,2.50,35.83,14.631,20,45908,1945,25254,1527255,1,2.85,0.00,0
geo-ka,tcpv4,bic,2,1000,1000,2.50,33.69,15.563,20,46041,4186,26672,1737544,1,3.01,0.00,0
geo-ka,tcpv4,vegas,3,1000,1000,2.50,34.91,15.020,20,45880,705,24745,1432395,1,2.87,0.00,0
geo-ka,tcpv4,nv,3,1000,1000,2.50,135.33,3.874,20,45910,0,24538,1356909,2,2.63,0.00,0
geo-ka,tcpv4,vegas,1,1000,1000,2.50,39.38,13.315,20,45879,714,24878,1443257,1,7.80,0.00,0
geo-scint,tcpv4,hybla,3,200,200,2.51,26.33,3.982,5,9644,3716,7683,553128,6,4.99,3.86,0
geo-ka,tcpv4,hybla,2,1000,1000,2.50,32.90,15.938,20,46223,13707,30840,2275471,1,3.07,0.00,0
geo-ka,tcpv4,dctcp,2,1000,1000,2.50,33.69,15.563,20,45950,1941,25515,1526368,1,3.01,0.00,0
geo-ka,tcpv4,highspeed,2,1000,1000,2.50,33.69,15.563,20,45968,2118,25592,1555075,1,3.01,0.00,0
geo-scint,tcpv4,bbr,3,200,200,2.52,29.99,3.496,5,9435,0,5494,318062,7,5.08,3.00,0
geo-ka,tcpv4,veno,3,1000,1000,2.50,33.68,15.569,20,45946,1941,25496,1525406,1,2.96,0.00,0
geo-scint,tcpv4,reno,1,200,76,5.47,119.67,0.333,5,3764,0,2129,120520,20,7.01,5.13,0
geo-scint,tcpv4,cdg,3,200,44,2.51,119.26,0.193,5,2209,0,1351,77146,22,7.49,5.84,0
geo-scint,tcpv4,bbr,1,200,200,5.49,35.78,2.931,5,10307,0,5816,345762,11,9.94,11.13,0
geo-scint,tcpv4,cdg,1,200,45,5.49,119.85,0.197,5,2259,0,1337,75956,20,7.00,5.53,0
geo-scint,tcpv4,reno,3,200,200,2.51,27.20,3.855,5,9578,52,6152,383854,6,4.87,3.90,0
geo-ka,tcpv4,reno,2,1000,1000,2.50,33.69,15.562,20,45949,1941,25509,1526000,1,3.01,0.00,0
geo-ka,tcpv4,illinois,2,1000,1000,2.50,33.69,15.563,20,45969,2660,25841,1575897,1,3.01,0.00,0
geo-ka,tcpv4,lp,2,1000,1000,2.50,33.69,15.563,20,45951,1941,25515,1526366,1,3.01,0.00,0
geo-scint,tcpv4,dctcp,3,200,200,2.51,27.20,3.855,5,9575,48,6156,383719,6,4.87,3.91,0
geo-scint,tcpv4,bic,3,200,200,2.51,27.20,3.855,5,9571,52,6293,405380,6,4.87,3.90,0
geo-scint,tcpv4,htcp,3,200,200,2.51,27.20,3.856,5,9583,54,6157,384203,6,4.87,3.89,0
geo-ka,tcpv4,nv,1,1000,1000,2.50,135.77,3.862,20,45895,0,24520,1355970,4,5.44,0.00,0
geo-ka,tcpv4,scalable,2,1000,1000,2.50,34.20,15.331,20,46108,6275,27978,1932379,1,2.96,0.00,0
geo-scint,tcpv4,illinois,3,200,200,2.51,27.20,3.855,5,9560,52,6223,399503,6,4.88,3.90,0
geo-scint,tcpv4,highspeed,3,200,200,2.51,27.20,3.855,5,9577,56,6156,384255,6,4.88,3.91,0
geo-scint,tcpv4,htcp,1,200,200,5.52,62.11,1.688,5,9612,0,5273,297863,12,6.34,4.27,0
geo-ka,tcpv4,vegas,2,1000,1000,2.50,39.56,13.254,20,45875,719,24738,1432461,2,5.29,0.00,0
geo-ka,tcpv4,cdg,2,1000,686,2.50,149.24,2.410,20,31606,0,16697,924135,6,19.69,0.00,0
geo-ka,tcpv4,veno,1,1000,1000,2.50,35.44,14.794,20,45951,1941,25511,1526130,1,8.53,0.00,0
geo-scint,tcpv4,scalable,3,200,200,2.51,27.20,3.855,5,9556,42,6264,392922,6,4.87,3.90,0
geo-scint,tcpv4,lp,3,200,200,2.52,27.20,3.855,5,9577,52,6157,384176,6,4.87,3.89,0
geo-ka,tcpv4,yeah,2,1000,1000,2.50,33.69,15.562,20,46105,6256,27963,1907694,1,3.01,0.00,0
geo-scint,tcpv4,westwood,3,200,200,2.51,91.43,1.147,5,10128,46,7200,445310,17,7.76,6.86,0
geo-scint,tcpv4,bbr,2,200,200,2.51,31.72,3.305,5,9437,0,5212,297238,8,7.55,3.04,0
geo-ka,tcpv4,westwood,2,1000,1000,2.50,92.98,5.638,20,45961,1941,25523,1525215,4,21.60,0.00,0
geo-ka,tcpv4,htcp,2,1000,1000,2.50,34.72,15.101,20,45977,2325,25714,1594161,1,2.93,0.00,0
geo-scint,tcpv4,westwood,1,200,89,5.50,120.08,0.389,5,4390,0,2461,138943,20,6.99,4.51,0
geo-scint,tcpv4,yeah,3,200,200,2.51,27.20,3.856,5,9565,52,6295,407054,6,4.87,3.89,0
geo-scint,tcpv4,dctcp,1,200,73,5.52,119.26,0.321,5,3633,0,2037,115742,20,7.03,5.20,0
isl,tcpv4,cdg,3,4000,4000,0.20,25.20,83.219,100,182504,0,96599,5346489,1,0.94,0.09,0
isl,tcpv4,cubic,3,4000,4000,0.20,22.98,91.241,100,183218,164,93401,5237587,1,1.01,0.63,0
geo-scint,tcpv4,nv,3,200,109,2.51,120.05,0.476,5,5363,0,3047,174648,22,7.45,5.59,0
isl,tcpv4,cdg,1,4000,4000,0.20,28.61,73.289,100,182625,0,96522,5346984,2,2.94,0.23,0
isl,tcpv4,htcp,3,4000,4000,0.20,22.90,91.569,100,182861,1517,94540,5327511,1,1.01,0.41,0
geo-scint,tcpv4,bic,1,200,200,5.48,91.74,1.143,5,9666,0,5200,293472,19,7.11,4.87,0
isl,tcpv4,hybla,3,4000,4000,0.20,23.11,90.750,100,183153,866,97293,5446393,1,1.01,0.65,0
isl,tcpv4,htcp,1,4000,4000,0.20,24.09,87.043,100,183893,1479,96598,5444231,2,3.40,1.04,0
geo-scint,tcpv4,veno,3,200,200,2.52,27.20,3.855,5,9578,54,6157,384236,6,4.87,3.90,0
geo-scint,tcpv4,cubic,2,200,200,2.51,90.74,1.156,5,10103,0,5808,338426,26,9.24,8.62,0
geo-scint,tcpv4,nv,1,200,10,4.20,120.10,0.044,5,531,0,346,21158,20,6.98,7.72,0
isl,tcpv4,nv,3,4000,4000,0.20,35.71,58.725,100,182305,0,96452,5340159,1,0.70,0.14,0
isl,tcpv4,reno,3,4000,4000,0.20,22.95,91.383,100,182993,1456,96245,5396119,1,1.01,0.45,0
isl,tcpv4,bic,3,4000,4000,0.20,22.99,91.202,100,183488,3241,91574,5214011,1,1.02,0.71,0
geo-scint,tcpv4,vegas,3,200,151,2.51,119.74,0.661,5,7448,0,4594,270186,22,7.47,5.72,0
geo-scint,tcpv4,hybla,2,200,200,2.52,27.66,3.791,5,9753,4102,8449,657378,7,7.16,5.02,0
geo-scint,tcpv4,illinois,1,200,200,5.49,96.79,1.083,5,9533,0,5244,295100,19,6.76,3.30,0
isl,tcpv4,veno,3,4000,4000,0.20,22.92,91.518,100,183001,1463,96397,5404899,1,1.02,0.43,0
geo-scint,tcpv4,dctcp,2,200,57,2.52,119.52,0.250,5,2858,0,1707,98059,30,7.75,6.79,0
isl,tcpv4,nv,1,4000,4000,0.20,38.94,53.852,100,182504,0,96681,5352630,2,2.26,0.15,0
geo-scint,tcpv4,cdg,2,200,43,2.51,119.78,0.188,5,2210,0,1319,75548,30,7.73,7.29,0
isl,tcpv4,westwood,3,4000,4000,0.20,24.95,84.040,100,182715,1463,96822,5430583,1,0.95,0.20,0
isl,tcpv4,highspeed,3,4000,4000,0.20,22.96,91.332,100,183392,1457,96272,5396446,1,1.01,0.60,0
isl,tcpv4,bbr,3,4000,4000,0.20,23.19,90.445,100,182898,0,96906,5367422,1,1.01,0.30,0
geo-ka,tcpv4,nv,2,1000,1000,2.50,137.92,3.801,20,45878,0,24475,1353631,6,21.24,0.00,0
isl,tcpv4,veno,1,4000,4000,0.20,23.90,87.742,100,183258,1452,96984,5448023,2,3.40,0.68,0
isl,tcpv4,lp,3,4000,4000,0.20,22.97,91.310,100,182869,1447,96355,5398759,1,1.02,0.45,0
geo-scint,tcpv4,htcp,2,200,200,2.51,36.12,2.903,5,9838,0,5647,336383,8,6.75,6.50,0
isl,tcpv4,dctcp,3,4000,4000,0.20,22.93,91.441,100,182903,1454,96484,5404716,1,1.02,0.46,0
leo-s,tcpv4,bic,3,150,150,0.26,44.30,1.775,2,7231,0,4359,258056,22,5.20,3.71,0
geo-ka,tcpv4,veno,2,1000,1000,2.50,33.69,15.563,20,45949,1941,25513,1526292,1,3.01,0.00,0
leo-s,tcpv4,cdg,3,150,150,0.25,47.90,1.642,2,7071,0,3812,213871,25,5.26,2.14,0
isl,tcpv4,vegas,3,4000,4000,0.20,22.96,91.341,100,182392,0,94085,5214162,1,1.02,0.22,0
geo-scint,tcpv4,highspeed,1,200,59,5.47,119.08,0.260,5,2890,0,1666,94256,20,7.04,4.57,0
isl,tcpv4,illinois,3,4000,4000,0.20,22.94,91.417,100,182873,1637,95314,5324211,1,1.02,0.48,0
leo-s,tcpv4,bic,1,150,150,0.25,44.34,1.774,2,7347,0,4601,279568,20,4.87,4.55,0
geo-scint,tcpv4,veno,1,200,145,5.49,120.09,0.633,5,7031,0,3885,218588,20,6.98,3.95,0
leo-s,tcpv4,highspeed,3,150,150,0.26,45.03,1.746,2,7112,0,3910,221594,22,5.12,2.87,0
isl,tcpv4,scalable,3,4000,4000,0.20,23.03,91.060,100,183533,4261,88542,5195371,1,1.02,0.76,0
leo-s,tcpv4,htcp,3,150,150,0.26,44.95,1.750,2,7188,0,4054,232683,22,5.12,3.46,0
isl,tcpv4,bic,1,4000,4000,0.22,23.97,87.509,100,184528,2828,95217,5458610,2,3.40,1.33,0
geo-scint,tcpv4,reno,2,200,59,2.51,119.55,0.259,5,2953,0,1759,100424,30,7.75,6.47,0
geo-scint,tcpv4,scalable,1,200,129,5.49,119.52,0.566,5,6332,0,3449,194351,20,7.01,4.94,0
leo-s,tcpv4,bbr,3,150,150,0.26,44.94,1.750,2,7089,0,3847,216998,22,5.14,2.99,0
geo-scint,tcpv4,illinois,2,200,174,2.52,120.14,0.759,5,8739,0,4839,276614,30,7.71,6.21,0
leo-s,tcpv4,highspeed,1,150,150,0.26,44.67,1.760,2,7234,0,4126,240327,20,4.84,3.94,0
isl,tcpv4,yeah,3,4000,4000,0.19,22.86,91.743,100,182903,0,96528,5341119,1,1.02,0.35,0
isl,tcpv4,highspeed,1,4000,4000,0.20,24.10,87.034,100,184079,1465,97104,5468066,2,3.38,1.09,0
leo-s,tcpv4,lp,3,150,150,0.25,45.44,1.731,2,7163,0,3971,225827,22,5.08,3.16,0
leo-s,tcpv4,nv,3,150,150,0.26,47.78,1.646,2,7100,0,3914,222094,25,5.26,2.72,0
geo-scint,tcpv4,nv,2,200,30,2.51,120.14,0.131,5,1562,0,904,52116,30,7.71,8.13,0
geo-scint,tcpv4,bic,2,200,200,2.52,104.78,1.001,5,9594,0,5553,317396,28,8.33,4.29,0
leo-s,tcpv4,dctcp,3,150,150,0.26,45.19,1.740,2,7153,0,3970,226668,22,5.10,3.22,0
isl,tcpv4,lp,1,4000,4000,0.20,23.98,87.472,100,183417,1457,97009,5453211,2,3.40,0.75,0
leo-s,tcpv4,lp,1,150,150,0.26,44.85,1.754,2,7236,0,4118,239338,20,4.83,4.12,0
leo-s,tcpv4,cubic,3,150,150,0.26,44.65,1.761,2,7167,0,3988,227410,22,5.16,3.56,0
geo-scint,tcpv4,lp,1,200,78,5.50,119.14,0.343,5,3853,0,2164,122683,20,7.04,4.96,0
leo-s,tcpv4,vegas,3,150,150,0.25,47.84,1.644,2,7022,0,3805,212991,25,5.26,1.52,0
isl,tcpv4,vegas,1,4000,4000,0.20,24.97,83.991,100,182746,0,95208,5283311,2,3.29,0.40,0
leo-s,tcpv4,veno,3,150,150,0.26,46.17,1.703,2,7119,0,3907,221440,25,5.31,3.09,0
leo-opt,tcpv4,bbr,3,1000,1000,1.15,14.18,36.972,100,50647,0,22508,1368772,414,9.87,10.10,0
leo-s,tcpv4,illinois,3,150,150,0.26,44.24,1.778,2,7193,0,4033,231894,22,5.21,4.06,0
leo-s,tcpv4,hybla,3,150,150,0.26,44.98,1.749,2,7110,0,3905,220731,22,5.12,2.91,0
leo-s,tcpv4,vegas,1,150,150,0.26,46.80,1.680,2,6966,0,3760,209807,20,4.64,0.96,0
geo-scint,tcpv4,westwood,2,200,68,2.52,120.11,0.297,5,3442,0,1953,111986,30,7.71,7.61,0
geo-scint,tcpv4,yeah,1,200,136,5.53,120.11,0.594,5,6673,0,3730,211131,20,6.98,4.66,0
geo-scint,tcpv4,scalable,2,200,106,2.51,120.11,0.463,5,5380,0,3017,173216,30,7.71,7.90,0
leo-opt,tcpv4,bbr,1,1000,1000,0.11,11.80,44.445,100,49722,0,22449,1342234,302,8.70,8.28,0
leo-s,tcpv4,bbr,1,150,150,0.26,46.86,1.678,2,7030,0,3789,212523,20,4.64,2.28,0
leo-opt,tcpv4,bic,3,1000,1000,0.33,36.18,14.493,100,50550,0,24111,1420631,827,10.00,9.53,0
leo-s,tcpv4,scalable,3,150,150,0.25,44.22,1.779,2,7285,0,4190,243755,22,5.20,4.69,0
isl,tcpv4,cubic,1,4000,4000,0.20,23.94,87.591,100,184714,76,96805,5402800,2,3.40,1.36,0
isl,tcpv4,cdg,2,4000,4000,0.20,25.12,83.489,100,182642,0,96298,5336117,2,1.95,0.29,0
leo-s,tcpv4,reno,3,150,150,0.26,44.50,1.767,2,7142,0,3965,226389,22,5.18,3.22,0
geo-scint,tcpv4,highspeed,2,200,46,2.52,119.51,0.202,5,2327,0,1386,79311,30,7.75,7.22,0
geo-scint,tcpv4,veno,2,200,83,2.52,120.12,0.362,5,4177,0,2431,139187,30,7.71,6.32,0
isl,tcpv4,htcp,2,4000,4000,0.20,23.81,88.087,100,184471,1452,96410,5402643,2,2.03,1.25,0
isl,tcpv4,hybla,1,4000,4000,0.20,24.27,86.425,100,183957,876,97849,5486786,2,3.37,1.00,0
leo-s,tcpv4,dctcp,1,150,150,0.26,44.46,1.769,2,7237,0,4090,237322,20,4.86,4.15,0
leo-opt,tcpv4,dctcp,3,1000,843,0.11,89.93,4.915,100,42495,0,22318,1289767,1912,9.95,8.96,0
geo-scint,tcpv4,vegas,1,200,72,5.48,119.14,0.317,5,3578,0,2017,113971,20,7.04,5.53,0
leo-s,tcpv4,yeah,3,150,150,0.26,44.52,1.767,2,7145,0,3957,225611,22,5.18,3.30,0
isl,tcpv4,bic,2,4000,4000,0.20,24.03,87.266,100,184814,2987,94824,5455607,2,2.01,1.45,0
leo-s,tcpv4,westwood,3,150,150,0.25,45.34,1.734,2,7120,0,3937,223819,22,5.09,2.98,0
isl,tcpv4,reno,1,4000,4000,0.20,23.91,87.714,100,183360,1448,96939,5446443,2,3.42,0.74,0
leo-opt,tcpv4,dctcp,1,1000,885,0.11,89.39,5.191,100,44701,0,23318,1348862,1825,9.66,8.91,0
leo-opt,tcpv4,illinois,3,1000,1000,1.18,26.99,19.426,100,50856,0,25131,1473618,641,9.93,9.94,0
isl,tcpv4,bbr,1,4000,4000,0.20,25.27,82.991,100,183280,0,96997,5379855,2,3.26,0.59,0
isl,tcpv4,highspeed,2,4000,4000,0.20,23.82,88.049,100,184439,1464,96960,5447243,2,2.02,1.24,0
leo-opt,tcpv4,highspeed,3,1000,529,0.11,89.73,3.091,100,26889,0,14424,831196,1910,9.96,9.51,0
leo-s,tcpv4,illinois,1,150,150,0.25,43.62,1.803,2,7312,0,4295,254260,20,4.94,4.99,0
isl,tcpv4,nv,2,4000,4000,0.20,50.73,41.336,100,183186,0,96726,5368384,5,10.42,0.58,0
leo-opt,tcpv4,illinois,1,1000,1000,0.12,15.33,34.208,100,49796,0,23081,1365606,361,8.70,8.12,0
isl,tcpv4,westwood,1,4000,4000,0.20,27.09,77.403,100,183024,1451,97054,5441398,2,3.08,0.40,0
geo-scint,tcpv4,yeah,2,200,105,2.51,120.13,0.458,5,5238,0,2986,170114,30,7.71,6.61,0
isl,tcpv4,dctcp,1,4000,4000,0.20,23.91,87.700,100,183605,1468,97079,5456270,2,3.40,0.75,0
isl,tcpv4,lp,2,4000,4000,0.20,23.63,88.735,100,183551,1461,95964,5369487,2,2.04,0.72,0
isl,tcpv4,veno,2,4000,4000,0.20,23.67,88.618,100,183484,1451,96935,5443039,2,2.04,0.66,0
leo-opt,tcpv4,scalable,3,1000,1000,0.11,41.21,12.721,100,50676,0,25661,1496222,930,10.08,9.63,0
leo-opt,tcpv4,scalable,1,1000,1000,0.11,31.02,16.902,100,50098,0,23800,1400535,654,9.02,8.63,0
isl,tcpv4,cubic,2,4000,4000,0.20,23.85,87.943,100,184669,160,93308,5240619,2,2.02,1.32,0
leo-s,tcpv4,scalable,1,150,150,0.26,43.99,1.788,2,7353,0,4719,288867,20,4.90,4.50,0
isl,tcpv4,illinois,1,4000,4000,0.20,24.11,86.975,100,183919,1684,95353,5381648,2,3.39,0.93,0
isl,tcpv4,vegas,2,4000,4000,0.20,24.65,85.079,100,182904,0,93452,5181140,2,1.97,0.41,0
leo-opt,tcpv4,cubic,3,1000,601,0.11,89.62,3.516,100,30473,0,16323,939322,1905,9.95,9.45,0
leo-s,tcpv4,cdg,1,150,150,0.26,47.99,1.639,2,6987,0,3763,210064,22,5.10,1.26,0
geo-scint,tcpv4,lp,2,200,54,2.52,120.13,0.236,5,2738,0,1636,93907,30,7.71,7.30,0
leo-opt,tcpv4,cdg,3,1000,733,0.11,90.01,4.270,100,37185,0,19720,1138785,1914,9.97,9.54,0
isl,tcpv4,hybla,2,4000,4000,0.19,23.85,87.930,100,184026,871,97224,5435555,2,2.02,0.99,0
leo-opt,tcpv4,yeah,3,1000,1000,0.11,37.57,13.954,100,50488,0,25666,1488963,858,10.09,9.26,0
leo-s,tcpv4,bic,2,150,150,0.26,45.48,1.729,2,7236,0,4855,301987,30,5.26,4.15,0
isl,tcpv4,scalable,1,4000,4000,0.20,23.87,87.874,100,184717,4271,90576,5324621,2,3.42,1.31,0
leo-opt,tcpv4,yeah,1,1000,1000,0.11,35.11,14.931,100,49950,0,25618,1481890,734,9.43,8.31,0
leo-opt,tcpv4,lp,3,1000,835,0.11,90.16,4.856,100,42039,0,22062,1273167,1917,9.96,8.86,0
leo-s,tcpv4,yeah,1,150,150,0.26,44.63,1.762,2,7178,0,3936,223910,20,4.84,3.47,0
isl,tcpv4,reno,2,4000,4000,0.23,23.66,88.629,100,183511,1452,97006,5444851,2,2.04,0.72,0
leo-s,tcpv4,bbr,2,150,150,0.26,45.83,1.716,2,7193,0,3949,224435,30,5.22,4.05,0
leo-s,tcpv4,htcp,1,150,150,0.26,43.73,1.798,2,7282,0,4195,245271,20,4.94,4.78,0
isl,tcpv4,yeah,1,4000,4000,0.20,24.21,86.624,100,183154,0,96959,5377411,2,3.38,0.54,0
leo-s,tcpv4,highspeed,2,150,150,0.26,45.81,1.717,2,7223,0,4204,244863,30,5.22,3.57,0
isl,tcpv4,westwood,2,4000,4000,0.19,25.72,81.538,100,182940,1445,97013,5431240,2,1.90,0.37,0
leo-opt,tcpv4,hybla,3,1000,539,0.11,90.10,3.137,100,27107,0,14597,839259,1915,9.96,8.67,0
leo-s,tcpv4,dctcp,2,150,150,0.26,45.80,1.717,2,7230,0,4202,245426,30,5.22,3.85,0
leo-s,tcpv4,cubic,1,150,150,0.26,44.16,1.781,2,7218,0,3995,228616,20,4.88,4.14,0
leo-opt,tcpv4,htcp,3,1000,622,0.11,90.09,3.620,100,31446,0,16606,958758,1915,9.96,9.23,0
leo-s,tcpv4,nv,1,150,150,0.26,50.14,1.568,2,7032,0,3803,213111,22,4.92,1.92,0
leo-s,tcpv4,lp,2,150,150,0.26,45.76,1.719,2,7237,0,4242,247404,30,5.23,3.90,0
leo-opt,tcpv4,vegas,3,1000,658,0.11,90.09,3.829,100,33383,0,17763,1025796,1915,9.96,9.48,0
geo-scint,tcpv4,vegas,2,200,52,2.51,120.06,0.227,5,2616,0,1546,88424,30,7.71,6.57,0
leo-s,tcpv4,cdg,2,150,150,0.26,48.55,1.620,2,7073,0,3825,214583,30,4.97,2.29,0
leo-opt,tcpv4,cubic,1,1000,724,0.11,89.75,4.229,100,36280,0,19401,1114698,1832,9.66,8.30,0
leo-s,tcpv4,illinois,2,150,150,0.25,44.02,1.787,2,7423,0,4759,287527,30,5.42,4.88,0
leo-s,tcpv4,hybla,1,150,150,0.26,44.66,1.761,2,7135,0,3956,225133,20,4.84,3.08,0
leo-s,tcpv4,veno,1,150,150,0.25,44.61,1.763,2,7202,0,4093,237374,20,4.84,3.58,0
isl,tcpv4,bbr,2,4000,4000,0.20,23.52,89.155,100,183266,0,96963,5377894,2,2.04,0.58,0
leo-s,tcpv4,vegas,2,150,150,0.26,48.20,1.631,2,7047,0,3827,214108,30,4.99,1.67,0
leo-s,tcpv4,htcp,2,150,150,0.26,45.46,1.730,2,7235,0,4243,248175,30,5.26,3.80,0
isl,tcpv4,dctcp,2,4000,4000,0.20,23.63,88.733,100,183315,1450,96839,5432459,2,2.04,0.72,0
leo-opt,tcpv4,bic,1,1000,1000,0.11,24.55,21.355,100,50408,0,23144,1389502,536,9.19,9.28,0
leo-opt,tcpv4,reno,3,1000,859,0.11,90.15,4.996,100,43181,0,22537,1302590,1916,9.96,8.75,0
leo-opt,tcpv4,bbr,2,1000,1000,0.11,14.25,36.798,100,50287,0,21950,1323715,382,9.36,9.15,0
leo-opt,tcpv4,nv,3,1000,129,0.11,89.15,0.759,100,6619,0,4146,234384,1895,9.96,9.71,0
leo-s,tcpv4,scalable,2,150,150,0.26,46.45,1.693,2,7555,0,5146,322200,30,5.16,4.05,0
leo-s,tcpv4,reno,1,150,150,0.26,44.53,1.766,2,7239,0,4119,239784,20,4.86,4.10,0
isl,tcpv4,illinois,2,4000,4000,0.20,23.74,88.323,100,183636,1683,95785,5363875,2,2.03,0.91,0
leo-opt,tcpv4,hybla,1,1000,566,0.55,89.13,3.329,100,28521,0,15322,878587,1822,9.67,8.50,0
leo-s,tcpv4,nv,2,150,150,0.25,55.26,1.423,2,7098,0,3860,217051,32,5.00,2.52,0
isl,tcpv4,scalable,2,4000,4000,0.20,23.76,88.255,100,184722,4236,89455,5251092,2,2.03,1.45,0
leo-s,tcpv4,yeah,2,150,150,0.26,46.61,1.687,2,7223,0,4017,229581,30,5.14,3.86,0
leo-s,tcpv4,westwood,1,150,150,0.26,45.56,1.726,2,7136,0,4022,230134,20,4.77,3.11,0
leo-opt,tcpv4,veno,3,1000,1000,0.11,65.99,7.945,100,50197,0,26341,1523260,1439,9.84,8.79,0
isl,tcpv4,yeah,2,4000,4000,0.20,23.66,88.632,100,183114,0,96920,5373870,2,2.04,0.51,0
leo-opt,tcpv4,highspeed,1,1000,686,0.11,89.37,4.025,100,34674,0,17982,1045698,1825,9.67,8.89,0
leo-opt,tcpv4,westwood,3,1000,770,0.11,90.16,4.478,100,38969,0,20634,1190505,1916,9.96,9.38,0
leo-opt,tcpv4,dctcp,2,1000,854,0.11,89.56,4.999,100,43279,0,22678,1309984,1904,10.03,8.87,0
leo-s,tcpv4,veno,2,150,150,0.26,46.32,1.698,2,7209,0,4201,243829,30,5.18,3.30,0
leo-opt,tcpv4,illinois,2,1000,1000,0.11,22.57,23.232,100,50007,0,24094,1409002,528,9.39,8.65,0
leo-opt,tcpv4,reno,1,1000,922,0.12,89.15,5.422,100,46520,0,24298,1410559,1822,9.66,8.96,0
leo-s,tcpv4,cubic,2,150,150,0.26,45.25,1.738,2,7207,0,3983,227191,30,5.28,3.83,0
leo-opt,tcpv4,bic,2,1000,1000,0.11,27.41,19.128,100,50037,0,23205,1376874,625,9.49,8.65,0
leo-opt,tcpv4,cubic,2,1000,586,0.11,89.56,3.431,100,29889,0,16005,921384,1903,10.03,9.16,0
leo-opt,tcpv4,cdg,1,1000,834,0.11,89.55,4.883,100,41826,0,22191,1277902,1828,9.65,8.69,0
leo-opt,tcpv4,scalable,2,1000,1000,0.12,32.02,16.372,100,49798,0,24157,1413337,729,9.73,8.15,0
leo-opt,tcpv4,lp,1,1000,875,0.11,89.30,5.137,100,44320,0,23005,1336771,1824,9.67,8.89,0
leo-s,tcpv4,hybla,2,150,150,0.26,47.07,1.671,2,7168,0,3992,228222,30,5.10,3.42,0
leo-opt,tcpv4,yeah,2,1000,1000,0.12,39.79,13.176,100,50071,0,23526,1373943,885,9.52,8.52,0
leo-opt,tcpv4,westwood,1,1000,929,0.12,89.27,5.456,100,46819,0,24168,1400367,1823,9.66,8.69,0
leo-opt,tcpv4,highspeed,2,1000,566,0.12,89.75,3.306,100,28538,0,14853,861101,1908,10.10,8.78,0
leo-s,tcpv4,reno,2,150,150,0.27,45.76,1.718,2,7202,0,4081,234768,30,5.15,3.83,0
leo-opt,tcpv4,hybla,2,1000,548,0.11,90.10,3.189,100,27616,0,14708,846715,1914,10.09,8.82,0
leo-opt,tcpv4,htcp,1,1000,698,0.11,89.18,4.104,100,35040,0,18040,1049811,1822,9.66,8.51,0
leo-opt,tcpv4,vegas,1,1000,774,0.13,89.51,4.534,100,38790,0,20138,1160753,1839,9.67,8.36,0
leo-s,tcpv4,westwood,2,150,150,0.27,47.09,1.670,2,7193,0,4133,235759,30,5.06,3.28,0
leo-opt,tcpv4,lp,2,1000,844,1.16,89.43,4.948,100,42870,0,21279,1240924,1914,10.09,9.61,0
leo-opt,tcpv4,reno,2,1000,811,0.12,90.20,4.714,100,40916,0,20910,1210755,1918,10.11,8.84,0
leo-opt,tcpv4,nv,1,1000,190,0.12,90.21,1.104,100,9608,0,5664,320545,1844,9.66,8.23,0
leo-opt,tcpv4,cdg,2,1000,795,0.13,90.04,4.629,100,40287,0,20846,1205314,1923,10.10,9.30,0
leo-opt,tcpv4,vegas,2,1000,603,0.12,89.21,3.544,100,30612,0,15994,924195,1911,10.10,9.48,0
leo-opt,tcpv4,veno,1,1000,1000,0.14,79.63,6.584,100,50037,0,25430,1470653,1644,9.76,8.36,0
leo-opt,tcpv4,westwood,2,1000,738,0.35,89.25,4.335,100,37510,0,19414,1121988,1912,10.09,9.32,0
leo-opt,tcpv4,htcp,2,1000,571,0.13,89.34,3.351,100,28847,0,14566,848416,1914,10.09,8.93,0
leo-opt,tcpv4,nv,2,1000,169,0.14,89.32,0.992,100,8526,0,5043,285327,1911,10.10,8.47,0
leo-opt,tcpv4,veno,2,1000,1000,0.13,86.52,6.060,100,50574,0,26052,1509594,1868,10.13,9.48,0
```

</details>
