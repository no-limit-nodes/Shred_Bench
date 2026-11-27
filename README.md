<h1 align="center">Solana Shred Feed Benchmark: Compare ShredStream Providers on One Host</h1>

<p align="center">
  <b>Every published shred-latency benchmark in this market was run by the company that won it. This is the tool for running your own.</b><br>
  <sub>shredbench: a single-file, dependency-free Python harness that compares two or more raw Solana shred feeds arriving on the same machine, plus a synthetic feed generator, a self-test, and tuning notes. Maintained by <a href="https://nolimitnodes.com">NoLimitNodes</a>, which sells one of the feeds you might point it at.</sub>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square"></a>
  <a href="#quickstart-benchmark-two-shred-feeds"><img alt="Python 3.8+" src="https://img.shields.io/badge/python-3.8%2B-blue?style=flat-square"></a>
  <a href="#repo-layout"><img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-green?style=flat-square"></a>
  <a href="#how-it-works"><img alt="Transport UDP" src="https://img.shields.io/badge/transport-UDP-brightgreen?style=flat-square"></a>
  <a href="#self-test"><img alt="Self-test 8 checks" src="https://img.shields.io/badge/self--test-8%20checks-informational?style=flat-square"></a>
  <a href="https://solana.com"><img alt="Solana Mainnet" src="https://img.shields.io/badge/solana-mainnet-9945FF?style=flat-square"></a>
</p>

<p align="center">
  <a href="#quickstart-benchmark-two-shred-feeds">Quickstart</a> ·
  <a href="#why-one-host">Methodology</a> ·
  <a href="#what-it-measures">Metrics</a> ·
  <a href="#before-you-trust-a-run">Before you trust a run</a> ·
  <a href="#self-test">Self-test</a> ·
  <a href="#what-this-cannot-tell-you">Limits</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## What this is

shredbench is an open-source **Solana shred feed benchmark**. It compares two or more raw shred feeds (ShredStream-style UDP delivery from different providers) on one host, honestly: on your machine, in your region, against your actual providers. Every feed lands on the same box on a different port, and one monotonic clock times every packet, so there is no cross-host clock sync to trust.

It reports, per feed: throughput, coverage of the union of all shreds seen, first-arrival win rate, kernel socket drops, and arrival-delta percentiles against a baseline feed. No dependencies. Python 3.8+. MIT.

**If you've been looking for any of these, you're in the right place:**

- A **Solana shred latency benchmark** you can run yourself instead of trusting a vendor's chart
- A way to **compare ShredStream providers** side by side on the same machine
- A way to **benchmark Jito ShredStream against other shred feeds**, measuring arrival, coverage and win rate together
- A **shred feed win rate** metric: how often each feed delivered a shred first
- A fix for **UDP receive buffer drops** when receiving Solana shreds
- The **Solana shred wire format** (common header offsets, variant byte, FEC sets) in plain tables
- A **fake shred generator** for testing a receiver without paying for two live feeds

## Who this is for

- **Trading and MEV teams** choosing or renewing a shred provider and wanting numbers from their own execution box
- **Infrastructure engineers** running a migration from one feed to another and needing a before/after comparison
- **Shred providers** who want to publish results from a shared, readable tool instead of an in-house benchmark
- **Researchers** studying shred propagation, coverage gaps, and delivery jitter at one location

## Quickstart: benchmark two shred feeds

No API key, no account, no packages. Clone, then prove the harness works on loopback before you point real feeds at it.

```bash
git clone https://github.com/no-limit-nodes/Shred_Bench.git
cd Shred_Bench
chmod +x shredbench.py fakefeed.py selftest.py

# 1. Confirm the harness recovers a known lag and loss rate (loopback only, ~20 s)
python3 selftest.py

# 2. Point each provider at a different UDP port on the same host, then:
./shredbench.py --feed provider-a=20000 --feed provider-b=20001 --seconds 3600
```

Output has this shape:

```
$ ./shredbench.py --feed provider-a=20000 --feed provider-b=20001 --seconds 3600

window 3600.0s   union 2841503 shreds   baseline 'provider-a'

feed             pkts/s    unique   cover%    win%  missing   drops   bad
-------------------------------------------------------------------------
provider-a       1581.2   2839912    99.94   61.30     1591       0     0
provider-b       1578.9   2836604    99.83   38.70     4899       0     0

arrival delta vs 'provider-a' (ms, negative = faster than baseline)

feed                 p1      p10      p50      p90      p99  only-base  only-this
---------------------------------------------------------------------------------
provider-b        -1.84    -0.42    +0.31    +1.90    +4.77       4899       1591
```

> The block above shows the **shape** of the output, not a published result.
> Generating your own is the entire point of the tool.

## Why one host

The obvious way to benchmark two feeds is to run each on the machine nearest it and compare timestamps. This does not work. You are comparing two clocks, and NTP drift on ordinary hardware exceeds the millisecond differences you are trying to detect. At this scale, clock skew is not a correction you apply. It is the entire signal.

shredbench sidesteps it: both feeds are delivered to the **same box** on different ports, and one `CLOCK_MONOTONIC` reading (`time.monotonic()`) times every packet. No sync, no skew correction, no trust required.

The cost of that design is that it measures delivery to *one* location. That is usually what you want. You care about the feed reaching the box that executes, not a feed averaged over someone's global footprint.

## Usage and flags

Point each provider at a different UDP port on the same host, open those ports to each provider's source address only, then:

```bash
./shredbench.py \
  --feed provider-a=20000 \
  --feed provider-b=20001 \
  --feed provider-c=20002 \
  --baseline provider-a \
  --seconds 3600 \
  --json run-$(date +%F).json
```

| Flag | Default | Meaning |
|---|---|---|
| `--feed NAME=PORT` | required | Repeatable. One per provider. Names may use letters, digits, `_`, `.` and `-`. |
| `--seconds N` | `900` | Capture window. Ctrl-C stops early and still reports. |
| `--baseline NAME` | first feed | Which feed the deltas are measured against. |
| `--bind ADDR` | `0.0.0.0` | Listen address. |
| `--rcvbuf BYTES` | `67108864` (64 MiB) | `SO_RCVBUF` request. The kernel clamps this to `net.core.rmem_max`. |
| `--json PATH` | none | Also write the full report as JSON. |

At startup shredbench prints, per feed, the port and the receive buffer the kernel actually granted. If any granted buffer is under 16 MiB, the report ends with a note telling you to raise `net.core.rmem_max` and re-run.

### JSON report

`--json` writes the same data as the table, plus the raw counters:

- Top level: `window_seconds`, `union_shreds`, `baseline`, `feeds`, `deltas_vs_baseline_ms`
- Per feed: `name`, `port`, `rcvbuf_bytes`, `datagrams`, `datagrams_per_sec`, `unique_shreds`, `data_shreds`, `coding_shreds`, `duplicates`, `unparseable`, `oversize`, `kernel_drops`, `coverage_pct`, `missing_vs_union`, `first_arrivals`, `win_rate_pct`
- Per non-baseline feed: `compared_shreds`, `p1`, `p10`, `p50`, `p90`, `p99`, `only_on_baseline`, `only_on_this_feed`

## What it measures

| Metric | Meaning |
|---|---|
| `cover%` | Share of all shreds seen (union across feeds) that this feed delivered |
| `win%` | Share of shreds where this feed arrived **first**. The metric that matters. |
| `missing` | Shreds another feed delivered and this one did not |
| `drops` | Kernel-side socket drops, from `/proc/net/udp` (shown as `-` where unavailable) |
| `bad` | Unparseable or oversize datagrams (over 1228 bytes) |
| `p1…p99` | Arrival delta against the baseline feed, in milliseconds. Negative means faster than baseline. |

**Read `cover%` and `drops` before you read the latency numbers.** A feed that wins on p50 while dropping 2% of shreds is not faster, it is incomplete. And if `drops` is non-zero you are measuring your own socket rather than the network. See [`docs/tuning.md`](docs/tuning.md), then run again.

`win%` is the headline. Median delta describes the typical shred; win rate tells you how often a feed actually got there first, which is closer to what determines whether you see an opportunity before someone else. Ties count for nobody: a win needs a strictly earlier arrival.

Duplicate copies of the same `(slot, index)` on one feed are counted but only the first arrival is used.

## Before you trust a run

1. **Raise the receive buffer.** The kernel clamps `SO_RCVBUF` to `net.core.rmem_max` and reports back *double* what it accepted. shredbench prints what it actually got. If that number is small, fix it:
   ```bash
   sudo sysctl -w net.core.rmem_max=134217728
   ```
2. **Run through real congestion.** A quiet Sunday tells you nothing about the Friday you actually trade. An hour is a minimum; a full day is better.
3. **Run more than once.** One window is an anecdote; three across different days is a finding.
4. **Check `drops` is zero on every feed.** Otherwise you benchmarked your host.
5. **Change nothing else.** Same host, same NIC, same kernel, same window.

[`docs/tuning.md`](docs/tuning.md) covers where packets die (NIC ring, softirq backlog, socket buffer, your code), why the buffer is a time budget rather than a size, persisting sysctls, bursty versus scattered loss, what to monitor permanently, and a five-minute checklist.

## Self-test

`selftest.py` runs a synthetic feed with a known lag (0.6 ms) and loss rate (3%) on loopback ports 20910 and 20911 for a 20-second window, and asserts that shredbench recovers both. It exits non-zero on failure, uses loopback only, and is safe to run in CI.

```bash
$ python3 selftest.py
  ok    union is close to slots x 64   (union=24026 expected~25600)
  ok    feed a saw everything   (coverage=100.0%)
  ok    feed b coverage recovers injected 3% loss   (coverage=97.012% expected~97.0%)
  ok    p50 delta recovers injected 0.6 ms lag   (p50=0.731ms expected~0.6ms)
  ok    faster feed wins the majority of first arrivals   (win_rate=99.9%)
  ok    no kernel drops on either feed   (drops=[0, 0])
  ok    no unparseable or oversize datagrams
  ok    data and coding shreds classified evenly   (a: 12015d/12011c)

all 8 checks passed
```

`fakefeed.py` is usable on its own. Each `--to` is `NAME=PORT:LAG_MS:LOSS_FRACTION`:

```bash
./fakefeed.py --to fast=20010:0:0.0 --to slow=20011:0.6:0.03 --slots 500
./shredbench.py --feed a=20010 --feed b=20011 --seconds 30 --bind 127.0.0.1
```

| `fakefeed.py` flag | Default | Meaning |
|---|---|---|
| `--to NAME=PORT:LAG_MS:LOSS` | required | Repeatable. One synthetic feed per target. |
| `--host` | `127.0.0.1` | Destination host. |
| `--slots` | `100` | Number of slots to emit. |
| `--slot-interval` | `0.05` | Seconds to sleep between slots. |

Each synthetic slot is one SIMD-0317-shaped FEC set: 32 merkle data shreds (1203 bytes) and 32 merkle coding shreds (1228 bytes).

## How shreds are identified

Only the common header. No `solana-ledger` dependency, no decoding, no FEC reconstruction. Integers are little-endian.

| Offset | Size | Field |
|---|---|---|
| `0x00` | 64 B | ed25519 signature |
| `0x40` | 1 B | variant |
| `0x41` | 8 B | `u64` slot |
| `0x49` | 4 B | `u32` shred index |
| `0x4d` | 2 B | `u16` shred version |
| `0x4f` | 4 B | `u32` FEC set index |

The common header is 83 bytes (`0x53`); anything shorter is counted as unparseable. The variant byte classifies the shred: `0xa5` legacy data, `0x5a` legacy coding, high nibble `0x8` merkle data, high nibble `0x4` merkle coding. Anything else is unparseable.

`(slot, index)` is stable across providers, which is what makes the comparison possible. Full detail, including the variant byte, sizes, header layouts past the common header, and FEC bandwidth maths, is in [`docs/shred-format.md`](docs/shred-format.md).

Start with [`examples/shred_peek.py`](examples/shred_peek.py) if you just want to confirm a feed is alive. It binds `0.0.0.0:20000`, requests a 128 MiB receive buffer, and prints slot, index, shred type and size for every packet.

## What this cannot tell you

- **Arrival, not usefulness.** Shreds still have to be reconstructed and decoded. If one provider ships raw UDP and another ships decoded transactions, this compares packets, not time-to-signal.
- **One destination.** By design. Your Frankfurt result says nothing about Tokyo.
- **Loss upstream of every feed.** If all providers missed a shred it is not in the union and nothing here knows it existed.
- **Reliability over time.** A day of measurement tells you about a day.

## Use cases

- **Provider selection.** Run every candidate feed into your execution host for a day and compare `win%`, `cover%` and `missing`.
- **Migration runbooks.** Keep your existing feed as the baseline and measure a candidate with `examples/sidebyside.py` or `shredbench.py --baseline`.
- **Contract reviews.** Re-run against your current provider on a schedule and keep the `--json` reports as a dated record.
- **Receiver tuning.** Use `drops`, `rcvbuf_bytes` and `docs/tuning.md` to confirm your host is not the bottleneck.
- **Receiver development.** Use `fakefeed.py` to generate shreds with controlled lag and loss while building your own consumer.

## How it works

shredbench opens one non-blocking UDP socket per feed, requests the configured `SO_RCVBUF`, and records the kernel's drop counter for each socket from `/proc/net/udp`. A single `selectors` loop drains every socket and stamps each datagram with `time.monotonic()`. It parses `(slot, index)` and the variant from the common header and keeps the first arrival per shred per feed.

At the end of the window it builds the union of all shreds seen, credits each shred to the feed with the strictly earliest arrival, computes coverage and missing counts, and reports p1/p10/p50/p90/p99 of the per-shred arrival delta against the baseline for shreds both feeds delivered.

## shredbench.py vs sidebyside.py: when to pick which

**Use `shredbench.py`** for any real evaluation. It handles any number of feeds, classifies data and coding shreds, counts duplicates, unparseable and oversize datagrams, reads kernel drop counters, computes coverage and win rate against the union, and writes JSON.

**Use `examples/sidebyside.py`** when you want a stripped-down two-feed comparison you can paste into a migration runbook. It takes `--a` (baseline port), `--b` (candidate port), `--seconds` (default 600) and `--bind`, prints datagram, unique, oversize and short counts per feed, shreds on both, shreds only on A or only on B, and p1 to p99 of B minus A (negative means B is faster). It does not check the variant byte or read kernel drops.

## Repo layout

```
.
├── shredbench.py          # the benchmark harness
├── fakefeed.py            # synthetic shred generator with configurable lag and loss
├── selftest.py            # asserts the harness recovers a known lag and loss rate
├── examples/
│   ├── shred_peek.py      # bind a socket, print slot/index/type
│   └── sidebyside.py      # stripped-down two-feed comparison for a migration runbook
├── docs/
│   ├── shred-format.md    # wire format, variant bytes, FEC sets, bandwidth maths
│   └── tuning.md          # why your receiver drops packets and how to stop it
├── LICENSE                # MIT
└── README.md
```

## FAQ

<details>
<summary><b>How do I benchmark Solana shred feed latency?</b></summary>

Deliver every feed to the same host on separate UDP ports, then run `./shredbench.py --feed a=20000 --feed b=20001 --seconds 3600`. One monotonic clock times both feeds, so no clock sync is involved. Check `drops` and `cover%` first, then read `win%` and the p1 to p99 arrival deltas.
</details>

<details>
<summary><b>Why can't I compare shred feeds measured on two different servers?</b></summary>

Because you would be comparing two clocks. NTP drift on ordinary hardware is larger than the millisecond differences between shred feeds, so the skew becomes the result. shredbench avoids this by receiving every feed on one machine and timing each packet with a single `CLOCK_MONOTONIC` reading. The trade-off is that it measures one location only.
</details>

<details>
<summary><b>What is shred win rate and why does it matter more than p50?</b></summary>

Win rate (`win%`) is the share of shreds where a feed arrived strictly first among all feeds. Median delta describes the typical shred, but win rate tells you how often a feed actually got there first. That is closer to what decides whether you see an opportunity before someone else does.
</details>

<details>
<summary><b>Why does shredbench report kernel drops, and how do I fix them?</b></summary>

UDP has no backpressure, so a slow receiver loses packets silently. shredbench reads per-socket drops from `/proc/net/udp`. Non-zero drops mean you measured your own socket, not the network. Raise `net.core.rmem_max` (for example `sudo sysctl -w net.core.rmem_max=134217728`), follow `docs/tuning.md`, and re-run.
</details>

<details>
<summary><b>Can shredbench compare raw shreds with Yellowstone gRPC or decoded streams?</b></summary>

No. It compares raw shred packets by `(slot, index)`. Shreds still have to be reconstructed and decoded, so if one provider ships raw UDP and another ships decoded transactions, packet arrival is not time-to-signal. Use it to compare shred feeds against each other, and measure decoded feeds with a separate end-to-end test.
</details>

<details>
<summary><b>How long should a shred feed benchmark run?</b></summary>

An hour is a minimum and a full day is better, because a quiet period tells you little about congested trading hours. Run at least three windows on different days, keep the same host, NIC, kernel and window each time, and confirm `drops` is zero on every feed before comparing results.
</details>

<details>
<summary><b>Does shredbench need a validator, Rust, or any Python packages?</b></summary>

No. It is a single Python 3.8+ file using only the standard library, and it reads only the 83-byte shred common header. There is no `solana-ledger` dependency, no decoding and no FEC reconstruction. Kernel drop counters come from `/proc`, so drops show as `-` on systems without it.
</details>

<details>
<summary><b>Is shredbench biased toward the company that maintains it?</b></summary>

NoLimitNodes maintains it and sells one of the feeds you might test, which is why the code is short enough to read in ten minutes and the methodology is written down. `selftest.py` proves it recovers a known lag and loss rate. If you think it measures any provider unfairly, open an issue.
</details>

## Learn more on NoLimitNodes Academy

- [Solana slots, blocks and commitment explained](https://nolimitnodes.com/academy/solana-slots-blocks-commitment-explained). Background on the slots that shreds are keyed by.
- [Ways to get real-time Solana data, compared](https://nolimitnodes.com/academy/ways-to-get-real-time-solana-data-compared). Where raw shreds sit relative to RPC, WebSockets and gRPC.
- [Send Solana transactions that land](https://nolimitnodes.com/academy/send-solana-transactions-that-land). The execution side that early shred data feeds into.

## Invitation to providers

If you sell shred delivery and think this measures you unfairly, open an issue. If you think it measures you fairly, run it and publish your numbers. A market where several providers publish comparable results from the same tool is better for buyers than one where each publishes a benchmark they won.

## Contributing

Issues and pull requests are welcome, especially from providers and from anyone who finds a case where the numbers do not match reality. Run `python3 selftest.py` before submitting a change to the harness.

## License

[MIT](./LICENSE).

## Related resources

Written by the NoLimitNodes engineering team:

- [Solana ShredStream Guide: Shreds, Turbine, Forks, and Bots](https://nolimitnodes.com/blog/solana-shredstream-guide). Protocol walkthrough.
- [Yellowstone gRPC vs WebSockets](https://nolimitnodes.com/blog/yellowstone-grpc-vs-websockets-real-time-solana-data). The layer above shreds.
- [How to Evaluate a Solana Data-Stream Provider](https://nolimitnodes.com/blog/how-to-evaluate-solana-data-stream-provider). The checklist this tool operationalises.
- [Solana VPS vs VDS vs Bare Metal](https://nolimitnodes.com/blog/solana-vps-vds-bare-metal-trading-bot). What to run the receiver on.
- [What is a Solana shred?](https://nolimitnodes.com/glossary/solana-shred) Glossary entry.

External references:

- [solana-foundation/specs: p2p/shred.md](https://github.com/solana-foundation/specs/blob/main/p2p/shred.md). Upstream shred format reference.
- [Jito ShredStream documentation](https://docs.jito.wtf/lowlatencytxnfeed/). The best-known shred delivery service.
- [Solana documentation](https://solana.com/docs). Core protocol concepts.

---

Built by [NoLimitNodes](https://nolimitnodes.com): bare-metal Solana [RPC](https://nolimitnodes.com/products/rpc-nodes), [Yellowstone gRPC](https://nolimitnodes.com/products/grpc-nodes), [Enhanced Streams](https://nolimitnodes.com/products/datastreams) and [ShredStream](https://nolimitnodes.com/products/shredstream). We sell one of the feeds you might point this at, which is exactly why the tool is open, the methodology is written down, and the code is short enough to read in ten minutes. Do not take our word for anything; run it.

<p align="center">
  <b>Ready to benchmark your own shred feeds?</b><br>
  <a href="#quickstart-benchmark-two-shred-feeds">Run the self-test, then point your providers at it →</a>
</p>
