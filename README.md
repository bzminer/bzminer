# bzminer

A high performance NVIDIA, AMD, Intel, Apple Silicon and CPU cryptocurrency miner
and hardware monitor. Runs on Windows, Linux and macOS.

Join us on Discord: https://discord.gg/NRty3PCVdB

## Algorithms and coins

| `-a` name | coin | dev fee | devices | what it is |
|---|---|---|---|---|
| `bramring` | — | none | — | — |
| `c29` | Tari | 1% | NVIDIA, Intel Arc Battlemage, AMD | Tari Cuckaroo29: 29-bit graph, chained SipHash block64, 42-edge cycles. Requires approximately 10 GiB free VRAM. Automatic optimization and measured performance qualification are RTX 3090-specific; other supported NVIDIA devices retain reference settings. CPU mining is not implemented. Not interchangeable with C29AE, C29D, C29Z or C29S. |
| `cfx`, `octopus`, `conflux` | Conflux | 1% | NVIDIA · AMD · Intel | Octopus uses a growing DAG. When it exceeds GPU memory, CUDA can store up to 2 GiB in system RAM and OpenCL can generate missing nodes on demand. Both reduce hashrate. BzMiner checks each candidate on the CPU. Replace the entire placeholder with your Core Space mainnet address including the cfx: prefix. Use --worker for the rig name. Never enter recovery words or wallet passwords. |
| `cn/gpu` (or `cn`) | Conceal | 1% | NVIDIA · AMD · Intel · Apple · CPU | A privacy chain with on-chain deposits and interest, on CryptoNight-GPU since its 2021 fork. |
| `cn/gpu` (or `cn`) | Ryo | 1% | NVIDIA · AMD · Intel · Apple · CPU | The chain CryptoNight-GPU was written for; mined here through MoneroOcean. |
| `ergo` | Ergo | 1% | NVIDIA · AMD · Intel · Apple | A smart-contract proof-of-work chain built on an extended UTXO model. Autolykos v2 is memory-hard: it builds a ~2 GB table in VRAM before it can mine, so a card needs the room for it. Wallet addresses start with '9'. |
| `etchash`, `etc` | Ethereum Classic | 0.50% | NVIDIA · AMD · Apple | The original Ethereum chain, still proof-of-work; ECIP-1099 halved its epoch, so its DAG is about half ETHW's at a comparable height. |
| `ethash`, `ethw`, `ethereumpow` | EthereumPoW | 0.50% | NVIDIA · AMD · Apple | The proof-of-work fork kept alive after Ethereum moved to proof-of-stake. |
| `rvn` (or `kawpow`) | Ravencoin | 1% | NVIDIA · AMD · Intel · Apple | A Bitcoin-derived chain for issuing and transferring user-created assets. |
| `xna` (or `kawpow`) | Neurai | 1% | NVIDIA · AMD · Intel · Apple | A Ravencoin fork aimed at tying asset tokens to IoT devices and AI data. |
| `neoxa` (or `kawpow`) | Neoxa | 1% | NVIDIA · AMD · Intel · Apple | A Ravencoin fork built around gaming and in-game reward tokens. |
| `meowcoin` (or `kawpow`) | Meowcoin | 1% | NVIDIA · AMD · Intel · Apple | A community-run Ravencoin fork with the same asset layer. |
| `clore` (or `kawpow`) | Clore | 1% | NVIDIA · AMD · Intel · Apple | A Ravencoin fork whose coin pays for time on a GPU-rental marketplace. |
| `nebhash`, `neb`, `nebhash2`, `nebhash-v2`, `neb_kepler`, `nebhash_kepler`, `neb_tess`, `nebhash_tess` | Neural Engine Byte (NEB) | 1% | NVIDIA · AMD · CPU | Neural Engine Byte (NEB), proof-of-work neural network training over exoplanet light curves. Supports regular mining (Kepler + TESS with optional automatic per-slot OC), Kepler-only (`neb_kepler`), TESS-only (`neb_tess`), true parallel dual mining with Pearl on NVIDIA RTX 30/40/50 series (`--a1 nebhash --a2 pearl` / `start_neb_pearl`), and priority switching with Pearl (`--a1 neb_tess --a2 pearl`, until NEB block 30420; after it every job is a combined ticket and NEB mines full time). A NEB bech32m address (neb1..., 62 characters). |
| `nexa` | — | 2% | — | — |
| `pearl`, `pearlhash` | Pearl | 2% | NVIDIA · AMD · Intel · Apple · CPU | A zk proof-of-work chain: every share is a STARK proof, so it is far heavier per hash than an ordinary algorithm and the hashrate numbers look small. Also mines solo against your own node. Wallet addresses start with 'prl1'. |
| `quantus` | Quantus | 2% | NVIDIA · AMD · Intel Battlemage · CPU | A post-quantum proof-of-work chain. Its hash is Poseidon2 over the 64-bit Goldilocks field, which is arithmetic rather than memory work, so it runs on the GPU and the CPU alike. Also mines solo against your own node. Wallet addresses start with 'q' and are 49 characters long. |
| `randomx`, `rx/0`, `xmr`, `monero`, `zeph`, `zephyr`, `sal`, `salvium` | Monero, Zephyr, Salvium | 1% | NVIDIA · AMD · CPU | A privacy chain that hides sender, receiver and amount by default. RandomX (rx/0) is deliberately CPU-friendly and ASIC-hostile; it runs on a GPU too, but slower than the CPU beside it. A Monero address. The worker name is a separate --worker argument, not a suffix on the address. |
| `sha256d` | — | none | NVIDIA · AMD · Intel · CPU | The open-source SDK example: a complete algorithm plugin - CPU and GPU kernels, pool-stratum scaffold, bench job source. Not worth mining; SHA-256d is ASIC territory. |
| `verus`, `verushash` | VERUS | 1% | NVIDIA · AMD · Intel · Apple · CPU | A hybrid proof-of-work / proof-of-stake chain with an identity and currency protocol on top. VerusHash v2.3 (solution v9 and later, since the December 4, 2026 fork) mines on the CPU and GPUs; older work still mines v2.2. A Verus R-address. The worker name is a separate --worker argument, not a suffix on the address. |
| `warthog` | Warthog | 2% | NVIDIA · AMD · Intel · Apple **and** CPU | A chain whose janushash proof-of-work is deliberately split across both processors: the GPU filters sha256t and the CPU runs VerusHash over the same nonces. Neither half finds anything alone. Wallet addresses are 48 hex characters. |
| `x16rv2`, `bcbo`, `bitcoboost` | BitcoBoost | 1% | NVIDIA · AMD · Intel · Apple · CPU | BitcoBoost, a Bitcoin Core fork mined with X16RV2. A BitcoBoost bech32 address (bb1q...). The pool pays it directly in the block's coinbase; there is no account to register. |
| `xelis` | XELIS | 1% | NVIDIA · AMD · Intel · CPU | A privacy-oriented BlockDAG with encrypted balances and homomorphic transfers. Wallet addresses start with 'xel:'. |
| `zecnero`, `zmr`, `rx/zecnero2`, `randomx/zecnero2`, `rx/zmr2`, `randomzecnero`, `rx/zecnero`, `randomx/zecnero`, `rx/zmr` | Zecnero | 1% | CPU | A shielded Orchard privacy chain mined on the CPU with RandomX v2 (`rx/zecnero2`, Argon2d salt `ZecneroRX\x01`, 384-instruction VM programs, 4-round AES register mixing and Blake2b-256 PoW commitments). A lowercase Zecnero Unified Address (`nu1...`, 107 characters) or transparent coinbase address (`N1...`). The worker name is passed via --worker. |

**Warthog needs both a GPU and the CPU.** Neither half finds anything alone, so
disabling either one stops the rig. Every other algorithm mines on whichever of
its listed device types are present.

The five KawPow coins share one algorithm, and **the name you give `-a` is what
picks the chain you mine**: `-a rvn`, `-a xna`, `-a neoxa`, `-a meowcoin` or
`-a clore` names your chain outright, while `-a kawpow` names only the algorithm.
Each coin has its own address format, so the wallet changes with the name.

"Intel" means an Intel Arc or integrated GPU through OpenCL; "Apple" means an
Apple Silicon GPU through Metal, on macOS. Algorithms with a Metal path —
including `ergo`, `kawpow`, `pearl`, `verus`, `warthog`, `ethash`, `cn` and
`x16rv2` — use the GPU on a Mac. `xelis`, `randomx` and `zecnero` mine on the CPU there,
and `pearl`, `verus`, `cn` and `x16rv2` can use both. macOS has had no CUDA
since 10.13, and OpenCL on an Apple GPU is left to Metal, so an algorithm
without a Metal kernel simply has no Mac GPU to use.

The dev fee is declared by each algorithm, printed in the log at startup, and
listed here straight from the shipped binary — so what you read is what you run.
`bzminer --list-algos` prints your own copy's algorithms and fees as JSON.

## Download

Take the archive for your platform from the [latest release][releases], unpack it,
and check the SHA-256 published beside it.

[releases]: ../../releases

```bash
tar -xzf bzminer_<version>_linux.tar.gz && cd bzminer_<version>_linux
```

One archive per platform. Every algorithm, every hardware monitor, all four
console screens and the web dashboard are compiled **into the binary** — there is
nothing else to download and no plugins folder to manage.

| | |
|---|---|
| `bzminer_<ver>_windows.zip` | Windows x64 |
| `bzminer_<ver>_linux.tar.gz` | Linux x64 |
| `bzminer_<ver>_macos.tar.gz` | macOS, Apple Silicon (arm64) |

Inside: the binary, a launcher per algorithm (`start_xelis.sh` / `.bat` and so
on), `start_oc_example` with copy-pasteable overclocking & undervolting examples,
`start_oc_sweep` for [finding a mining overclock](#find-a-mining-overclock-with-an-oc-sweep),
`start_multi_algo` for mining two at once in one miner (Pearl on the GPUs,
RandomX on the CPU: `--a1 pearl --a2 randomx --p1 ... --p2 ...`), `start_pearl_c29` for
the automatic NVIDIA/AMD shared-GPU route using MoneroOcean (`--a1 pearl --a2 c29`),
`start_neb_pearl` for true parallel NebHash + Pearl dual mining on NVIDIA RTX
30/40/50 series (`--a1 nebhash --a2 pearl`) with commented priority-switching
alternatives (`--a1 neb_tess --a2 pearl`), `start_proxy_*` /
`start_worker_*` for a farm on one pool connection (one box holds the pool
connection with `--proxy_port 4100`, every other rig mines through it with
`-p bzproxy://<proxy>:4100`, and each rig is a light-blue row in the proxy's
tables and dashboard), a fully commented `config.txt`, and `readme.txt`.

There is also a **lite** build and a separate **plugins** archive. The lite binary
has nothing compiled in and loads everything from a `plugins/` folder beside it;
the content is identical, so take the full build unless you specifically want to
replace one plugin without shipping a new miner.

macOS blocks unsigned downloads outright — if it refuses to open, clear the
quarantine flag once, in the unpacked folder:

```bash
xattr -dr com.apple.quarantine .
```

### Or run it in Docker

On Linux there is nothing to unpack. The image carries the miner **and the GPU
userspace it needs**, so a rig needs a kernel driver and Docker and nothing else
— no ROCm install, no libc++, no hunting for an OpenCL ICD loader.

```bash
docker run --rm -it --gpus all \
    bzminer/bzminer -a pearl -o stratum+tcp://pool:port -w <wallet>
```

Arguments are passed straight through, so anything on this page works unchanged.
With no arguments it runs `/data/config.txt`, which is the working directory —
mount a folder there to keep your config, the log and any `plugins/` on your own
disk:

```bash
docker run --rm -it --gpus all -v /opt/bzminer:/data bzminer/bzminer
```

`--gpus all` is NVIDIA, and needs the NVIDIA Container Toolkit on the host. AMD
and Intel are passed by device instead:

```bash
# AMD: /dev/kfd is the compute interface, /dev/dri the render nodes
docker run --rm -it --device /dev/kfd --device /dev/dri \
    --group-add video --group-add render bzminer/bzminer -a pearl ...

# Intel
docker run --rm -it --device /dev/dri --group-add render bzminer/bzminer ...
```

Without those groups every `open()` is `EACCES` and the cards simply do not
appear. A commented `docker-compose.yml` covering all three, plus what
overclocking and the MSR profiles additionally need, is in
`bzminer_v100.99_docker.tar.gz` below.

### Or build the image yourself

`bzminer_v100.99_docker.tar.gz` is the same `Dockerfile`, entrypoint and
compose file the published image is built from, plus a `build.sh` that assembles
it from the Linux download:

```bash
tar xzf bzminer_v100.99_docker.tar.gz && cd bzminer_v100.99_docker
curl -LO .../bzminer_v100.99_linux.tar.gz
./build.sh
```

Nothing is compiled — it packages the released binary as published, so the
SHA-256 inside the image you build matches the table below. Useful for an
air-gapped rig, a private registry, or your own Docker Hub namespace:

```bash
docker login
./build.sh --tag docker.io/<youruser>/bzminer:v100.99 --push
```

`BUILDING.md` inside that archive covers pinning ROCm, changing the base image,
and what is in the image and why.

Tags are `bzminer/bzminer:<version>` (an exact release, never moves) and
`bzminer/bzminer:latest` (the current public release — a beta or release
candidate is published under its own version tag only, so `latest` never points
at a pre-release). The same image is on GitHub as `ghcr.io/bzminer/bzminer`,
pushed from the same build, so the two registries are interchangeable — use
ghcr.io if Docker Hub's rate limits are in your way.

The binary in the image is the one in `bzminer_<version>_linux.tar.gz`, byte for
byte: the image packages it as built rather than recompiling, so its SHA-256
matches the download and its integrity seal is the one verified at release time.

NVIDIA is the one thing not baked in, and cannot be: `libcuda.so.1` is versioned
against the host's kernel module, so the Container Toolkit injects the host's own
copy at `--gpus all` time. A pinned copy would break on the next driver update.

## Monitoring without mining

bzminer can run as a **hardware monitor with no mining at all**: every sensor it can
read, on the console and in the web dashboard, and nothing hashing.

```bash
./bzminer --dmon
```

Then open **<http://127.0.0.1:4014/>**. No wallet, no pool, no algorithm — it
needs none of them. Useful for watching a rig that is busy with something else,
for checking sensors before you commit a card to a job, or simply as a permanent
sensor readout for a machine.

The same thing from `config.txt` (`"dmon": true`), and the same thing implicitly:
a run with no pool configured, or with `"pool": []`, falls into monitoring mode
rather than exiting, and says so in the log.

Which sensors are shown is `--metrics`:

```bash
./bzminer --dmon --metrics temps,powers,clocks
./bzminer --metrics ?            # every group and live metric on this machine
```

A group expands to every sensor of that kind the machine actually reports, so
`temps` on a card with per-die sensors gives you all of them without naming one.
Columns nothing reports are dropped rather than filled with dashes. The groups are
`temps`, `clocks`, `powers`, `fans`, `volts`, `currents`, `pcie`, `utilization`,
`memory`, `timings`, `counters`, `performance` and `all`; any single column name
and any vendor metric key (`pcie.tx`, `temp.vr_core`, …) works too.
[More on the monitoring screens below.](#monitor--the-sensor-table)

**One-shot inspection**, no mining, no dashboard, no screen — each prints and
exits:

```bash
./bzminer --gpu-info       # NVIDIA devices as CUDA sees them
./bzminer --cpu-info       # CPU topology and live metrics
./bzminer --ram-info       # memory modules, DRAM timings and SMBus temperatures
./bzminer --list-metrics   # every sensor this machine exposes
./bzminer --list-columns   # every console-table column name available here
./bzminer --list-algos     # algorithms in this build, with their dev fees
```

And the device page prints itself in full, once, when its output is redirected —
a complete hardware report for one card:

```bash
./bzminer -o device --device-select 1 --device-metrics all > rig.txt
```

## Start mining

Open the launcher for your coin, put your wallet in it, run it. Or go straight to
the command line:

```bash
./bzminer -a xelis -p stratum+ssl://us.vipor.net:5177 -w xel:YOUR_WALLET --worker rig1
```

Then open **<http://127.0.0.1:4014/>** for the dashboard.

The three flags that matter are the same for every algorithm: **`-a`** the
algorithm, **`-p`** the pool URL, **`-w`** your wallet. `--worker` names the rig at
the pool and is optional; `--pass` is the pool password where one is wanted. Note
that `-p` is the **pool**, not the password.

Every section below adds `--worker rig1` and nothing else. Anything from
[Overclocking](#overclocking), [several GPUs](#rigs-with-several-gpus--or-several-cpus)
or [pool failover](#pools-backups-and-failover) can be appended to any of them.

### XELIS

xelhash, on **GPUs and the CPU at once** on the same rig.

```bash
./bzminer -a xelis -p stratum+ssl://us.vipor.net:5177 -w xel:YOUR_WALLET --worker rig1
```

Pools: `stratum+ssl://us.vipor.net:5177` ·
`stratum+ssl://us.xelis.herominers.com:1225`. Solo to your own node with
`ws://127.0.0.1:8080`.

### Ergo

Autolykos v2, **GPU only**, and memory-hard: it builds a table of about 2 GB in
VRAM before it can mine, so a card needs the room for it and there is a pause at
startup — and again whenever the table is rebuilt — while it is filled. Cards with
less VRAM than the table needs are reported and skipped rather than quietly
producing nothing.

```bash
./bzminer -a ergo -p stratum+tcp://pool.us.woolypooly.com:3100 -w 9YOUR_ERGO_WALLET --worker rig1
```

On an **Apple Silicon** Mac the table comes out of unified memory, sized against
what Metal says it may use rather than against installed RAM. 2 GB fits an 8 GB
M2 with room to spare — but it is the machine's memory, so leave the Mac something
to live in.

Pools: `stratum+tcp://pool.us.woolypooly.com:3100`. MoneroOcean mines Autolykos2 and
pays in XMR — point `-w` at a Monero address and pin the algorithm in the
password:

```bash
./bzminer -a ergo -p stratum+tcp://gulf.moneroocean.stream:10128 \
  -w 4YOUR_MONERO_WALLET --pass "rig1~autolykos2"
```

### Conflux (CFX) — Octopus

Use `-a cfx`, `-a octopus` or `-a conflux` on NVIDIA GPUs from Ampere
onward (CUDA) or on AMD and Intel GPUs (OpenCL). The same launcher
works on all three. Intel requires a driver with SPIR-V 1.2 support.

At stage 309 the DAG alone takes **8.83 GiB per GPU**. It grows by
about 16 MiB every 524,288 blocks. Allow extra room for the light cache
and work buffers. If the DAG exceeds free GPU memory, mining runs
**much more slowly**.

* On NVIDIA, BzMiner can keep up to 2 GiB per GPU in pinned system RAM
  on Linux and Windows. It leaves at least 2 GiB of available RAM at
  allocation time. The log shows the memory split. PCIe speed matters,
  especially on risers.
* On AMD and Intel, BzMiner caches part of each page and generates the
  rest as needed. The log shows how many of the four nodes per page fit.
  Zero means all four are generated on demand.

```bash
./bzminer -a cfx -p stratum+tcp://cfx.kryptex.network:7027 -w cfx:YOUR_CFX_ADDRESS_HERE --pass x --worker rig1
```

Edit `start_cfx.bat` on Windows or `start_cfx.sh` on Linux. Replace the
entire placeholder with your [Core Space mainnet receiving address](https://doc.confluxnetwork.org/docs/general/mine-stake/mine/external-mining-software/),
including the `cfx:` prefix. Set a unique `--worker` name for each rig. BzMiner
sends `wallet/worker` to Kryptex automatically. Leave
`--pass x` as written in the launcher. **Never enter your wallet password or
recovery words.** The **1% dev fee** mines CFX on [Kryptex](https://pool.kryptex.com/en/cfx).

Run `./bzminer -a cfx --bench` to test the GPU without a wallet or pool.
On CUDA, start with the default of 4,194,304 nonces per batch. Try
`--intensity 256` for up to 16,777,216 nonces per batch. With the full
DAG on a GeForce RTX 30 or 50 series card, BzMiner can divide this
larger batch between two CUDA streams. This lets it check for a new
job before finishing the entire batch. On the desktop RTX 3060, this
mode checks for job changes every 262,144 nonces or sooner. It can
increase CPU use. Compare accepted work and
power over several hours before keeping the change.

On AMD Radeon Pro VII and Instinct MI50/MI60 cards using the native
`gfx906` kernel with a full DAG, the default allows up to 524,288 nonces
per launch. This can raise board power and hotspot temperature. If cooling
is limited, start with `--intensity 1` for 65,536 nonces per launch and
check temperatures after warm-up. Try `--intensity 2` for 131,072 nonces
if cooling allows. On a mixed rig, set `devices[].intensity` for the
individual card.

### Ethash and etchash — Ethereum Classic, EthereumPoW

**NVIDIA, AMD and Apple Silicon**, and **memory-hard**: both build a DAG in VRAM
before they can mine — several gigabytes of it, growing with the chain — so there
is a pause at startup while it is generated, and again each time the chain crosses
an epoch. A card without the room is reported and skipped rather than quietly
producing nothing.

On older AMD OpenCL drivers, Ethash and etchash automatically select a native
kernel for `Ellesmere` (including RX 470 and RX 480), `Tonga` or `Spectre`.
These kernels work without SPIR-V 1.4 and split the DAG into buffers of up to
1 GiB each. The whole DAG must still fit in VRAM with 256 MiB to spare.

**The `-a` name picks the chain, and it is not interchangeable.** Ethash and
etchash are the same algorithm, but ECIP-1099 halved Ethereum Classic's epoch, so
the same block height means a *different DAG* on each. Point `-a ethash` at an
Ethereum Classic pool and the miner builds the wrong DAG — a bigger one — and
every share it finds is worthless. Use `etchash` (or `etc`) for Ethereum Classic,
and `ethash` (or `ethw`, `ethereumpow`) for EthereumPoW.

```bash
# Ethereum Classic
./bzminer -a etchash -p stratum+tcp://etc.2miners.com:1010 -w 0xYOUR_ETC_WALLET --worker rig1
```

Because ETC's epoch is halved, its DAG is about **half** EthereumPoW's at a
comparable height — so a card that can no longer hold an ETHW DAG will usually
still mine ETC.

Pools: `stratum+tcp://etc.2miners.com:1010` ·
`stratum+ssl://etc.2miners.com:11010`. MoneroOcean takes etchash and pays in XMR
— point `-w` at a Monero address and pin the algorithm in the password, or it
will serve you whatever it happens to be mining:

```bash
./bzminer -a etchash -p stratum+tcp://gulf.moneroocean.stream:10128 \
  -w 4YOUR_MONERO_WALLET --pass "rig1~etchash"
```

EthereumPoW pools have thinned out a long way. `stratum+tcp://ethw.f2pool.com:6688`
was the one still answering when this release was built — and F2Pool signs you in
with your **account name**, not a wallet address:

```bash
# EthereumPoW
./bzminer -a ethash -p stratum+tcp://ethw.f2pool.com:6688 -w YOUR_F2POOL_ACCOUNT --worker rig1
```

### KawPow — Ravencoin, Neurai, Neoxa, Meowcoin, Clore

**GPU only.** Name the coin, not `kawpow`: the name is what selects the chain you
mine, and each coin has its own address format.

```bash
# Ravencoin
./bzminer -a rvn -p stratum+ssl://pool.us.woolypooly.com:55555 -w RYOUR_RVN_WALLET --worker rig1

# Neurai (rplant carries it on the ASIA host only)
./bzminer -a xna -p stratum+ssl://stratum-asia.rplant.xyz:17029 -w NYOUR_XNA_WALLET --worker rig1

# Neoxa
./bzminer -a neoxa -p stratum+ssl://stratum-eu.rplant.xyz:17069 -w GYOUR_NEOXA_WALLET --worker rig1

# Meowcoin
./bzminer -a meowcoin -p stratum+ssl://stratum-eu.rplant.xyz:17120 -w MYOUR_MEWC_WALLET --worker rig1
```

MoneroOcean takes any KawPow coin and pays in XMR:

```bash
./bzminer -a kawpow -p stratum+tcp://gulf.moneroocean.stream:10128 \
  -w 4YOUR_MONERO_WALLET --pass "rig1~kawpow"
```

No CUDA toolkit, NVRTC, ROCm compiler or Metal source is needed on the rig.
NVIDIA specializes KawPow's three-block random program through the driver's PTX
JIT with precompiled cubins as a fallback; AMD uses offline-native gfx code
objects and Apple a portable offline metallib, neither of which compiles anything
at runtime.

### Pearl

A zk proof-of-work: every share is a STARK proof, so it is far heavier per hash
than an ordinary algorithm and the hashrate numbers look small by comparison.
That is normal — judge it by accepted shares.

**K3 is the default** for standalone Pearl V3 on eligible RTX 30 and 40
series cards with at least 7 GiB of VRAM. It can raise hashrate and power
draw. For lower CPU use and potentially better efficiency, add
`--pearl-mode x8` to your mining command or add the following top-level
setting to `config.txt` and restart.

```json
{ "pearl": { "mode": "x8" } }
```

The RTX 6000 Ada also uses the long-K Pearl V3 kernels. Select
`--pearl-mode x8` to run the efficient X8 path on that card.

The mode applies to all eligible cards. Use `--pearl-mode k3` to restore
the default. K3 requires Windows or Linux x64, AVX2, POPCNT and at least
eight available logical processors. The planner leaves two logical
processors free and divides the remaining workers evenly among eligible
cards, with 4 to 32 workers per card. Cards mine on X8 while waiting for
a plan or if there are too few workers. Power can change when a plan
becomes ready. GPU efficiency excludes CPU power.

If two consecutive jobs change before K3 can use its first plan, the
planner pauses for 30 seconds while the card keeps mining on X8.
K3 then retries automatically, even if the job stays the same.

On RTX 50 series cards, standalone Pearl V3 uses X8 by default. To test
the experimental 8×16 K3 search on a whole GPU, set the environment
variable `BZ_PEARL_K3_SM120=1` before starting bzminer. In tests on the
5070 Ti, 5070 and 5060 Ti, K3 was slower and less efficient than X8.
Unset the variable or use `--pearl-mode x8` to disable the experiment.

The **40 GiB CMP 170HX with 70 SMs** has its own experimental K3
search for standalone Pearl V3. Use `--pearl-cmp-k3 1` or merge
`"pearl": {"mode":"k3","cmp_k3":1}` into `config.txt`. This adds one CPU
planner per CMP and uses about 6 GiB more GPU memory. Mining starts
on the usual paired kernel while the planner runs. Power may rise
when it switches. Use `--pearl-cmp-k3 0` (the default) to disable
it. Choosing `--pearl-mode x8` also keeps the CMP on its usual path.
The 64 GiB model and other CMP cards keep their existing kernels.

K3 skips redundant calculations when planning matrix products. CPUs with
AVX-512 also hash zero rows in batches. The RTX 3060 (28 SMs), RTX 3070 Ti
(48 SMs), RTX 4070 Ti SUPER (66 SMs) and desktop RTX 4090 (128 SMs) reuse
each plan across four sets of rows. This saves CPU work on long jobs
and uses about 48 MiB more GPU memory and 72 MiB more system memory per
card than a single set. All four models also use a specialized
kernel. If the CPU cannot verify that the intermediate sums fit the
kernel's range, mining continues on X8.

On the 28-SM RTX 3060 and 48-SM RTX 3070 Ti, K3 now uses eight sets
of columns per plan to reduce CPU use on long jobs. The 3060 also
groups work to reuse more data in cache. To reduce memory use, set
`--pearl-k3-bmult 2` on the 3060 or `--pearl-k3-bmult 4` on the 3070 Ti.
Each set you remove saves about 8 MiB of GPU memory and 12 MiB of
system memory per card when planning independently.

Cards preparing the same job with matching matrix sizes share the initial
CPU work and host memory for the common data. Each card searches its own
work. With four to six CPU workers per card, the 28-SM 3060 and 48-SM
3070 Ti skip some retries on the hardest parts of the first plan.
This reduces CPU work and can start K3 sooner, with a small possible
drop in peak hashrate. The miner still verifies the complete plan.
Later plans for that job use the full search.

For long jobs on the desktop 4090, `--pearl-k3-bmult 16` reuses each plan
across 16 sets of columns. This was the setting in our power tests.
The default is six or eight on that card and four on the 4070 Ti SUPER.
Set `pearl.k3_bmult` in the same JSON object (`"k3_bmult": 16`).
Use 0 for automatic selection or 1 through 16 for a fixed count.
Larger values require more memory and take longer to prepare when
the pool changes jobs. X8 ignores this setting. If you previously set
`BZ_PEARL_K3=0`, switch to `--pearl-mode x8`. Move any
`BZ_PEARL_K3_BMULT` value to `--pearl-k3-bmult`. The miner no longer
reads either variable.

```bash
./bzminer -a pearl -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET --worker rig1

# Efficiency OC example (NVIDIA: lock core, undervolt below VBIOS Vmin, lock memory low):
./bzminer -a pearl -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET --worker rig1 \
  --oc-lock-core-clock 1305 --oc-lock-core-voltage 700 --oc-lock-memory-clock 405

# Dual-rail NVIDIA (RTX 5070 Ti/5080/5090, RTX 3080/3080 Ti/3090) — also lower XBAR ratio & voltage:
./bzminer -a pearl -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET --worker rig1 \
  --oc-lock-core-clock 1305 --oc-lock-core-voltage 700 --oc-lock-memory-clock 405 \
  --oc-xbar-ratio 0.6 --oc-xbar-min-voltage 675
```

Pools: `stratum+tcp://us.pearl.herominers.com:1200` ·
`stratum+tcp://prl-us.kryptex.network:7048` ·
`stratum+tcp://pearl-cpu-eu1.luckypool.io:3370`.

On direct Pearl Stratum connections, BzMiner reconnects or tries the next
configured pool if a share has been pending for a minute and the pool has sent
no messages for that time. The log identifies the silent connection.

Pearl also mines **solo** — point `-p` at your own node's RPC URL instead of a
pool.

NVIDIA Hopper (`sm_90`) GPUs — including H100 PCIe, H100 NVL, H100 SXM, H200,
and MIG partitions with ≥ 8 GB VRAM — automatically use the native `sm_90a`
WGMMA Pearl kernel (any CUDA 12 driver; no extra flags required). The tuned
H100 profiles need a CUDA 13 driver (R580 or newer).

For Pearl v4 jobs on an FP8-enabled build, NVIDIA Hopper (`sm_90`) GPUs use
native `sm_90a` WGMMA H100 FP8 tensor cores automatically (`BZ_PEARL_FP8_HOPPER=0`
or `BZ_PEARL_FP8_DEVICE=b200` falls back to scalar B200 emulation). On supported
NVIDIA Ada GPUs, set `BZ_PEARL_FP8_DEVICE=h100` to use H100-compatible FP8
arithmetic. The miner picks the search's block shape for the card;
`BZ_PEARL_FP8_H100_BLOCK=queue64`, `queue96`, `ring96`, `slot64`, `slot96`,
`slot96r`, `slot96rp` or `wide` overrides it. The RTX 4090 uses `slot96rp`.

On an FP8-enabled build, the GeForce RTX 5070 Ti automatically uses the tuned
Blackwell B200 search when the card has enough free VRAM.
During standalone mining, the tuned RTX 5060 Ti 8 GB, 5070, 5070 Ti and
RTX PRO 6000 Blackwell profiles generate inputs in alternating groups of
16 values. This can lower board power or sustain higher clocks at the
same power limit. The input change does not adjust clocks or fans.
CUDA B200 mining uses less PCIe traffic and CPU time to build and check share
proofs.

On a full Ampere SM86 GPU with a CUDA 13 driver, set
`BZ_PEARL_FP8_DEVICE=h100` and `BZ_PEARL_FP8_H100_SM86=1` for the experimental
H100-compatible search. When the card's tensor cores run FP32 accumulate at
full rate, as on a tensor-unlocked card, the miner picks a faster search for
it automatically. `BZ_PEARL_FP8_H100_SM86_SEARCH=signmax` keeps the earlier one.

### NebHash — Neural Engine Byte (NEB)

NebHash v2 (`KEP1`) on **NVIDIA CUDA, AMD OpenCL, and CPU** (1% dev fee), with
embedded mainnet datasets and full CPU verification before share submission.
NebHash alternates between two network slots with very different hardware
profiles:

- **Kepler (slot 0):** compute- and cache-bound; benefits from locking NVIDIA
  memory down (`mem=810`) so more power budget goes to core clocks. RTX 40-series
  cards differ: see [NebHash on RTX 40-series](#nebhash-on-rtx-40-series-the-kernel-and-two-overclocks).
- **TESS (slot 1):** much higher hashrate and memory-bandwidth-sensitive;
  benefits from higher memory clocks (`mem=5001` on RTX 30/40 series,
  `mem=7001` on RTX 50-series Blackwell GDDR7).

#### NEB 1.1.0: the combined ticket from block 30420

From main-network block **30420** (about 2026-12-09 15:00 UTC) there are no
Kepler or TESS jobs any more. Every job is a **combined ticket**: each attempt
runs both models and is scored by one hash over the two results. This release
mines it on NVIDIA, AMD and the CPU. **Earlier bzminer releases stop finding
shares at that block, so update before it.**

The hashrate on screen drops at the fork. An attempt now costs about what a
Kepler attempt did (NVIDIA cards land at about 80% of their old Kepler rate), so
the TESS peaks are gone. The network difficulty follows the attempt rate; the
reward and the block spacing do not change. Each block brings a new model for one
of the two datasets, so every block the miner rebuilds that dataset's lookup
tables: under a second to a few seconds on NVIDIA, longer on AMD, then mining
resumes on its own.

What each mode does from block 30420:

| Mode | From block 30420 |
|---|---|
| `-a nebhash` | Mines the combined ticket. Nothing to change. |
| `-a nebhash` + `--oc-algo neb_kepler ... --oc-algo neb_tess ...` | Combined jobs run on the **`neb_kepler`** clocks, since every attempt is bound by the Kepler model: memory `810` on NVIDIA, which on an RTX 3090 cut power without costing hashrate (the same rate with memory at 810 and at stock, at a quarter less board power). RTX 40-series cards differ: there memory `810` costs hashrate, see [NebHash on RTX 40-series](#nebhash-on-rtx-40-series-the-kernel-and-two-overclocks). `--oc-algo nebhash ...` gives combined jobs clocks of their own. |
| `-a neb_tess` / `-a neb_kepler` | There are no single-dataset jobs left to wait for, so each mines the combined ticket like `-a nebhash`; the log says so once. |
| `--a1 neb_tess --a2 neb_kepler` | Every job counts as live for the first algorithm, so only pool 1 is mined. Use `-a nebhash` on one pool. |
| `--a1 nebhash --a2 pearl` (`start_neb_pearl`) | Keeps parallel dual mining: the combined ticket runs beside Pearl. |
| `--a1 neb_tess --a2 pearl` | Every job counts as live for NebHash, so it mines NebHash all the time and Pearl gets no turn. To mine both coins, use the parallel dual on NVIDIA RTX 30/40/50 series. |

#### Which NebHash mode to use

| Mode | Command / Script | When to use it |
|---|---|---|
| **Regular NebHash** | `-a nebhash` (`start_nebhash`) | Simplest setup. Mines both Kepler and TESS on one pool; ideal for AMD rigs, CPU, or stock NVIDIA cards. |
| **Regular + per-slot OC** | `-a nebhash --oc-algo neb_kepler ... --oc-algo neb_tess ...` | **Best for NVIDIA rigs mining NEB full-time.** One pool connection, zero reconnects, zero duplicate VRAM — automatically drops memory to `810` on Kepler and raises it on TESS. RTX 40-series cards differ on memory `810`: see [NebHash on RTX 40-series](#nebhash-on-rtx-40-series-the-kernel-and-two-overclocks). |
| **TESS only** | `-a neb_tess` | Mines only TESS (slot 1) and parks idle during Kepler windows. Use when testing TESS or pairing with an external workload. |
| **Kepler only** | `-a neb_kepler` | Mines only Kepler (slot 0) and parks idle during TESS windows. Use when dedicating a core-tuned / low-memory rig strictly to Kepler. |
| **TESS on Pool 1 + Kepler on Pool 2** | `--a1 neb_tess --a2 neb_kepler --p1 ... --p2 ...` | Mines each slot to a **different pool or wallet** with full VRAM release and automatic per-slot OC on every switch. |
| **NebHash + Pearl (parallel dual)** | `--a1 nebhash --a2 pearl` (`start_neb_pearl`) | **True simultaneous dual mining on NVIDIA RTX 30/40/50 series (`sm_86`/`sm_89`/`sm_120`, ≥ 8 GB VRAM).** Runs NebHash (INT32 ALU) and Pearl (Tensor cores) in parallel on the same GPU (~110–122% combined throughput after automatic startup calibration). Either order (`--a1 nebhash --a2 pearl` or `--a1 pearl --a2 nebhash`) works. |
| **NebHash TESS + Pearl (switching)** | `--a1 neb_tess --a2 pearl` | **Exclusive full-VRAM priority switching (NVIDIA & AMD).** Mines `neb_tess` on Priority 1 whenever TESS is active and automatically mines `pearl` during Kepler windows, keeping both pools connected, releasing 100% of VRAM on each switch, and swapping clocks automatically. |

#### Commands

```bash
# 1. Regular NebHash (Kepler + TESS on one pool — NVIDIA, AMD, or CPU)
./bzminer -a nebhash -p stratum+ssl://us-neb.2miners.com:19494 \
  -w neb1YOUR_NEB_ADDRESS_HERE --worker rig1

# 2. Regular NebHash with automatic per-slot memory clocks (RTX 30/40 series)
#    On RTX 50-series (Blackwell GDDR7), use mem=7001 for neb_tess instead of mem=5001.
#    On RTX 40-series cards memory 810 costs hashrate on a combined job:
#    see "NebHash on RTX 40-series" below.
./bzminer -a nebhash -p stratum+ssl://us-neb.2miners.com:19494 \
  -w neb1YOUR_NEB_ADDRESS_HERE --worker rig1 \
  --oc-algo neb_kepler mem=810 --oc-algo neb_tess mem=5001

# 3. TESS only (slot 1; parks during Kepler windows)
./bzminer -a neb_tess -p stratum+ssl://us-neb.2miners.com:19494 \
  -w neb1YOUR_NEB_ADDRESS_HERE --worker rig1 --oc-algo neb_tess mem=5001

# 4. Kepler only (slot 0; parks during TESS windows)
./bzminer -a neb_kepler -p stratum+ssl://us-neb.2miners.com:19494 \
  -w neb1YOUR_NEB_ADDRESS_HERE --worker rig1 --oc-algo neb_kepler mem=810

# 5. TESS on Pool 1 + Kepler on Pool 2 (separate pools/wallets + per-slot OC)
./bzminer --a1 neb_tess --a2 neb_kepler --cpu 0 \
  --p1 stratum+ssl://us-neb.2miners.com:19494 --w1 neb1YOUR_NEB_ADDRESS_HERE --worker1 rig1 \
  --p2 stratum+ssl://neb.2miners.com:19494 --w2 neb1YOUR_NEB_ADDRESS_HERE --worker2 rig1 \
  --oc-algo neb_tess mem=5001 --oc-algo neb_kepler mem=810

# 6. NebHash + Pearl true parallel dual mining (default in start_neb_pearl; NVIDIA RTX 30/40/50 series)
./bzminer --a1 nebhash --a2 pearl --cpu 0 \
  --p1 stratum+ssl://us-neb.2miners.com:19494 --w1 neb1YOUR_NEB_ADDRESS_HERE --worker1 rig1 \
  --p2 stratum+tcp://us.pearl.herominers.com:1200 --w2 prl1YOUR_PEARL_WALLET_HERE --worker2 rig1

# 7. NebHash TESS + Pearl automatic priority switching (AMD GPUs, older NVIDIA, or exclusive VRAM)
#    Use mem=7001 on RTX 50-series; omit the NVIDIA --oc-algo mem locks on AMD GPUs.
#    Replace neb_tess with neb_kepler if you want Kepler + Pearl instead.
./bzminer --a1 neb_tess --a2 pearl --cpu 0 \
  --p1 stratum+ssl://us-neb.2miners.com:19494 --w1 neb1YOUR_NEB_ADDRESS_HERE --worker1 rig1 \
  --p2 stratum+tcp://us.pearl.herominers.com:1200 --w2 prl1YOUR_PEARL_WALLET_HERE --worker2 rig1 \
  --oc-algo neb_tess mem=5001 --oc-algo pearl mem=810
```

Pools: `stratum+ssl://us-neb.2miners.com:19494` ·
`stratum+ssl://neb.2miners.com:19494` ·
`stratum+ssl://asia-neb.2miners.com:19494` ·
`stratum+tcp://us-neb.2miners.com:9494` (2Miners) ·
`stratum+ssl://us-central.lproute.com:3370` (LPRoute) ·
`stratum+tcp://stratum-eu2.suprnova.cc:7804` (Suprnova). Accepted `-a` names: `nebhash`, `neb`,
`nebhash2`, `nebhash-v2`, `neb_kepler`, `nebhash_kepler`, `neb_tess`,
`nebhash_tess`.

#### NebHash on RTX 40-series: the kernel and two overclocks

RTX 40-series cards have a combined-ticket kernel of their own from this
release. On an RTX 4090, the one card it was measured on, it gave 8 to 11% more
hashrate than the previous kernel at the same settings. That was measured in
December 2026 on Kepler models with 30 to 31% of their samples active; on a
denser model (40% active) one pair of runs measured 7%.

RTX 30-series and RTX 50-series cards use the same kernel. At stock settings,
in the same kind of test (the same jobs for both kernels, every share verified
by the pool, the two kernels taking turns), it gave:

| card | hashrate | hashrate per watt |
|---|---|---|
| RTX 3090 | +6.7% | +6.9% |
| RTX 3060 (12 GB) | +3.4% | +3.4% |
| RTX 5070 Ti | +5.6% | +8.4% |

RTX 50-series cards use it with an R570/R575 driver too, but there it gains
less: in the kernels built for those drivers it measured the same hashrate as
the previous kernel and about 4% more hashrate per watt. Other NVIDIA cards (RTX 20-series, A100,
CMP cards, H100, B200) keep the previous kernel: on the one CMP 170HX measured
it was 0.8% slower, and the others were not measured.

bzminer selects the kernel by itself. Each job's `nebhash combined tables ready`
log line prints the density of the model (`Kepler active`) and says which kernel
runs:

- the line ends in `lean kernel`: the new kernel is in use;
- the line ends in `lean kernel, not parking (...)`: the new kernel is in use in
  a slightly slower form, with the same results;
- the line ends in `lean kernel not used (...)`: the job's tables do not fit the
  new kernel, and the previous one runs;
- the line has none of these endings: the previous kernel runs. That is the case
  on the other cards named above and in dual mining.

The hashrate follows the network's current Kepler model, block by block: one RTX
4090 at one setting did 1.72 GH/s on one model and 2.02 GH/s on the next.
Compare settings, or miners, on the same blocks.

On these cards memory at `810` is an efficiency setting, not a free one. On an
RTX 4090 at a 2000 MHz core lock it cost 5.5% of the hashrate (with a standard
error of 1.6%, from four mining runs) and saved 25 W, which is 5.7% more
hashrate per watt; a kernel bench at the same lock measured 2.7% less hashrate
and 17 W less. `5001` keeps the full rate. The table above gives an RTX 3090
measurement in which memory `810` cost no hashrate; that does not carry over to
these cards.

```bash
# RTX 4090, hashrate: lock the core, undervolt under the lock, memory 5001, fan 100%
./bzminer -a nebhash -p stratum+ssl://us-neb.2miners.com:19494 \
  -w neb1YOUR_NEB_ADDRESS_HERE --worker rig1 \
  --oc-lock-core-clock 2450 --oc-lock-core-voltage 890 --oc-lock-memory-clock 5001 \
  --oc-fan-speed 100 --oc-delay-ms 30000

# RTX 4090, efficiency: core lock 2000 MHz at 775 mV, memory 810
./bzminer -a nebhash -p stratum+ssl://us-neb.2miners.com:19494 \
  -w neb1YOUR_NEB_ADDRESS_HERE --worker rig1 \
  --oc-lock-core-clock 2000 --oc-lock-core-voltage 775 --oc-lock-memory-clock 810 \
  --oc-delay-ms 30000
```

Measured on one RTX 4090 against a test pool that verifies every share, all on
the same three blocks: the hashrate command gave 1.84 GH/s at 386 W (one run,
2026-12-11) where the card at stock gave 1.70 GH/s at 395 W (one run,
2026-12-10), and the efficiency command gave 1.41 to 1.43 GH/s at 215 to 219 W
(three runs, 2026-12-11). In one of those three runs bzminer reported the
voltage lock as `partly applied` and held the card at 780 mV instead of 775 mV.

The efficiency setting is not this card's limit. It runs 50 MHz slower and 25 mV
higher than the last point that ran clean on a kernel bench during development
(2050 MHz at 750 mV), and the highest clock that holds at 775 mV was not
searched.

Both commands are one card's values. The lowest voltage that runs clean differs
from card to card: start 20 mV higher and step down. Keep a
`--oc-lock-core-clock` on whenever a core voltage or a positive core offset is
set, so that a light load cannot run the clock away, and use `--oc-delay-ms` so
that the overclock goes in once the card is mining.

### BitcoBoost (BCBO) — X16RV2

```bash
./bzminer -a bcbo -p stratum+tcp://seed1.bitcoboost.com:3333 -w bb1qYOUR_BITCOBOOST_ADDRESS
```

Mines on NVIDIA, AMD, Intel and Apple GPUs and on the CPU, and needs very little
video memory. The pool is BitcoBoost's own: it pays every miner directly in the
block's coinbase, so there is no account, and the address you log in with is the
address that gets paid. Log in with the **bare `bb1q` address and no `--worker`**,
which is the pool's documented login. The order of X16RV2's sixteen hash functions
changes with every block, so the rate moves a little from block to block; judge a
card over several blocks. Accepted `-a` names: `bcbo`, `bitcoboost`, `x16rv2`.

**Solo mining** points `-p` at your own synced BitcoBoost node's RPC instead
(`server=1` and RPC credentials in its config):

```bash
./bzminer -a bcbo -p http://127.0.0.1:38201 --pass rpcuser:rpcpass -w bb1qYOUR_BITCOBOOST_ADDRESS
```

`-w` is the address the block reward pays; bzminer has the node check it, and adds
the founder reward BitcoBoost's blocks must carry. Use `rpcuser` / `rpcpassword`
rather than the node's `.cookie`, which changes every time the node starts. A miner
on another machine needs `rpcbind` and `rpcallowip` set on the node. The 1% dev
fee still mines on BitcoBoost's pool during solo mining.

### RandomX — Monero

**CPU only.** `-a randomx`, `-a rx/0`, `-a xmr` and `-a monero` all select it.

```bash
./bzminer -a randomx -p stratum+ssl://gulf.moneroocean.stream:20128 -w YOUR_MONERO_WALLET --worker rig1
```

Pools: `stratum+ssl://gulf.moneroocean.stream:20128` ·
`stratum+ssl://xmr.2miners.com:12222` · `stratum+ssl://monero.herominers.com:1118`.

RandomX needs **2080 MB for its dataset plus 2 MB per mining thread**, and drops
to a slower low-memory mode if that does not fit. It uses huge pages where the
system allows them, and the startup line says which it got. More threads is not
always faster: each one wants 2 MB of cache, so past roughly *L3 size ÷ 2 MB* they
compete — see [`--cpu_threads`](#how-much-of-the-cpu-mines). A CPU without AES
instructions runs it roughly four times slower, and bzminer says so.

### Zecnero — ZMR

**CPU only.** `-a zmr`, `-a zecnero`, `-a rx/zecnero2`, `-a randomx/zecnero2`,
`-a rx/zmr2` and `-a randomzecnero` all select it (legacy `-a rx/zecnero` is
also supported).

```bash
./bzminer -a zmr -p stratum+tcp://zmr.rabidmining.com:9033 -w nu1YOUR_ZECNERO_WALLET --worker rig1
```

Pools: `stratum+tcp://zmr.rabidmining.com:9033` (plus regional `na-east-zmr`,
`na-west-zmr`, `eu-zmr`, `asia-zmr.rabidmining.com:9033` and solo `:9034`) ·
`stratum+ssl://stratum.zecnero.org:3334` · `stratum+tcp://zmr.ariabrain.com:3394` ·
`stratum+tcp://zmr.suprnova.cc:8394`.

Zecnero runs RandomX v2 (`rx/zecnero2`, 384-instruction VM programs, 4-round
per-iteration AES register mixing, Zecnero's `ZecneroRX\x01` Argon2d salt and
Blake2b-256 PoW commitments) through native x86-64 (SSE2, AVX2/BMI2,
AVX-512/VAES) and ARM64 (Apple Silicon and Linux AArch64) JIT compilers. Like
RandomX, it wants **2080 MB for its dataset (replicated per NUMA socket) plus
2 MB per mining thread** on huge pages, plus Administrator/PawnIO (Windows) or
`sudo` (Linux) for hardware-prefetcher MSR tuning. Zecnero Orchard Unified
Addresses (`nu1...`) use BIP-350 Bech32m and must be lowercase; if an accidental
mixed-case `Nu1...` address is passed, bzminer verifies the lowercase Bech32m
checksum and normalizes it automatically.

### VERUS

VerusHash v2.3 (solution v9+, with automatic v2.2 fallback for pre-v9 work), on
**the CPU and NVIDIA, AMD, Intel, and Apple Silicon GPUs**. Pass `--cpu` to mine
on the processor alone while the cards run another coin, or `--cpu 0` to mine on
GPUs only.

```bash
./bzminer -a verus -p stratum+tcp://na.luckpool.net:3956 -w YOUR_VERUS_ADDRESS.rig1

# CPU only (leave GPUs idle or free for another coin):
./bzminer -a verus --cpu -p stratum+ssl://bzdev.vipor.net:5140 -w YOUR_VERUS_ADDRESS.rig1
```

Pools: `stratum+tcp://na.luckpool.net:3956` · `stratum+ssl://bzdev.vipor.net:5140`.
The wallet is a Verus R-address, optionally with `.worker` appended — that form
carries the worker name, so `--worker` is not needed.

For a Windows rig with discrete AMD cards, put this batch file beside `bzminer.exe`
and replace `YOUR_VERUS_ADDRESS` with your wallet address.

```bat
@echo off
cd /d "%~dp0"
bzminer.exe -a verus -p stratum+tcp://na.luckpool.net:3960 -w YOUR_VERUS_ADDRESS.RX470x4 --pass x --amd --cpu 0 --igpu 0 -O log
pause
```

`--amd` selects AMD GPUs, `--cpu 0` disables CPU mining, and `--igpu 0`
excludes the APU's integrated graphics. The startup log still identifies the CPU
and reports that CPU mining is disabled. BzMiner bundles native Verus kernels for
AMD's legacy OpenCL driver (Windows Adrenalin, or amdgpu-pro on Linux and HiveOS)
on these older cards:

- Polaris: RX 470, RX 480, RX 570, RX 580, RX 590, RX 460, RX 560
- Fiji: R9 Fury, R9 Fury X, R9 Nano
- Tonga: R9 285, R9 380, R9 380X

The startup log reports which kernel each card loads. If a card is missing from Windows Device Manager or the startup log
shows a kernel load failure, check the driver installed for that card and try a
newer AMD driver compatible with your rig.

Accepted `-a` names (and `"algo"` values in `config.txt`): `verus`, `verushash`.
When the first job arrives the log says which VerusHash it is hashing, e.g.
`mining VerusHash 2.3 (block solution v9)`.

### Warthog

Needs a GPU **and** the CPU together. The GPU filters sha256t and the CPU runs
VerusHash over the same nonces; neither half finds anything alone, so disabling
either one stops the rig. The first two minutes show `calibrating verus` while it
works out how hard to drive the filter — a near-zero rate during that is expected,
not a fault.

```bash
./bzminer -a warthog -p stratum+ssl://us.vipor.net:5120 -w YOUR_48_HEX_WALLET --worker rig1
```

Pools: `stratum+ssl://us.vipor.net:5120` · `stratum+tcp://warthogunited.com:2001` ·
`stratum+tcp://pool.us.woolypooly.com:3140` · `stratum+tcp://us.acc-pool.pw:12000`.
Solo against your own node, either way it exposes work — `http://127.0.0.1:3000`
for RPC, or `stratum+tcp://127.0.0.1:3456` if you started the node with
`--stratum 0.0.0.0:3456`.

Warthog's CPU stage needs hardware AES and carry-less multiply: any x86-64 from
2013 on, or Apple Silicon. On anything else the miner says so and refuses rather
than pretending.

It runs on **Apple Silicon** with both halves on the one chip: the GPU filters
sha256t through Metal and the CPU runs VerusHash through the ARMv8 Crypto
Extensions.

It also plans the whole rig at once, because its two halves feed each other: it
groups CPU workers by shared L3 cache and measures each GPU's PCIe bandwidth so it
knows an x16 slot from an x1 riser, then sizes the candidate flow per card.
`--no-bandwidth-test` skips that measurement if you would rather save the second
per GPU at startup.

### SHA-256d

The open-source example that ships with the plugin SDK. It mines, but SHA-256d is
ASIC territory — it is there to be read and copied, not to earn.

```bash
./bzminer -a sha256d -p stratum+tcp://your-pool:3333 -w YOUR_WALLET
./bzminer --bench -a sha256d      # what start_sha256d does: no pool, just prove it runs
```

### Updating on a mining OS

Both scripts fetch **v100.99**, the version on this page, so they can be
pasted as they are. To move a rig to a later release, change the version at the
top of the script.

**MMPOS** — put this in *miner profile → advanced → "Initiate command prior to
miner launch"*. It downloads once; on every later launch the `if` sees the archive
already in `/tmp` and exits immediately, so it costs nothing per restart.

```bash
export version="v100.99"
if [ -f "/tmp/bzminer_${version}_linux.tar.gz" ]; then
exit 0
else
cd /tmp; wget https://github.com/bzminer/bzminer/releases/download/${version}/bzminer_${version}_linux.tar.gz; tar -xvf bzminer_${version}_linux.tar.gz; sudo cp -adpR bzminer_${version}_linux/bzminer /opt/mmp/miners/bzminer/
fi
```

**Hive OS** — run it over SSH or in the Hive web shell. You do **not** need to
know which bzminer version is installed: Hive keeps one folder per version under
`/hive/miners/bzminer/` and the flight sheet decides which one runs, so this
replaces the binary in *every* bzminer folder it finds and whichever one your
flight sheet points at gets the new build.

```bash
version=v100.99
cd /tmp && wget -q https://github.com/bzminer/bzminer/releases/download/${version}/bzminer_${version}_linux.tar.gz && tar -xf bzminer_${version}_linux.tar.gz || { echo "download failed"; exit 1; }
miner stop
n=0; for d in /hive/miners/bzminer/*/; do [ -d "$d" ] && cp -f "bzminer_${version}_linux/bzminer" "$d" && n=$((n+1)); done
[ "$n" -gt 0 ] && echo "updated $n bzminer folder(s)" || echo "no /hive/miners/bzminer/<version>/ found - install bzminer from the flight sheet first"
miner start
```

It prints how many folders it updated. `0` means bzminer has never been installed
from a flight sheet on that rig, so there is nothing to replace yet.

Both mining OSes rewrite the pool block from their own algorithm list, so an
algorithm bzminer gained after that front-end shipped cannot be picked in their
UI. `--force_algo <name>` (or `force_algo` in `config.txt`) overrides it whatever
wrote it — that is what it is for.

## LLM inference

bzminer can serve a **large language model** — a chat page in your browser and an
OpenAI-compatible API — on the same machine, and on the same graphics card, that
is mining. It is not an algorithm: no pool, no wallet, no shares. It is a third
way to run bzminer, beside mining and [monitoring](#monitoring-without-mining).

```bash
# serve a model, mine nothing
./bzminer --dmon --llm_model pearl-ai/Llama-3.1-8B-Instruct-pearl

# mine Pearl AND serve the model, on the same card
./bzminer -a pearl -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET \
          --llm_model pearl-ai/Llama-3.1-8B-Instruct-pearl

# open the page with no model chosen, and pick or download one there
./bzminer --dmon --llm_enabled
```

Then open **<http://127.0.0.1:4020/>**. A model you name but do not have is
downloaded on first use, into `models/` beside the binary. The log prints the
address as it starts:

```
inference page + OpenAI API: http://127.0.0.1:4020  (models in models)
```

**You need an NVIDIA card of compute capability 8.0 or better** — RTX 30-series
or newer, or the datacentre equivalents — and enough free VRAM for the model. A
CPU path exists (`--llm_device cpu`) and works, but it is slow enough that it is
for trying things out rather than serving anybody.

### Which models

Models come from **Hugging Face**, named `owner/repo`, and two are offered on the
page itself:

| model | size | needs |
|---|---|---|
| `pearl-ai/Llama-3.1-8B-Instruct-pearl` | ~9 GB | a 12 GB card |
| `pearl-ai/Llama-3.3-70B-Instruct-pearl` | ~72 GB | 80+ GB of VRAM |

Any other Hugging Face repo can be typed in, and it loads if it is a **safetensors**
checkpoint with a `tokenizer.json`, one of the architectures in the table below, and
weights in a format that architecture takes: compressed-tensors int7/int8 per channel,
fp8, or native FITQ v1 (`.fitq` INT8 Tensor Core trellis) for both dense models and
DeepSeek-V4.1-Flash MoE, and EXL3 for the large MoE models. Unquantised bf16 weights
run on the CPU path only. GGUF, CTranslate2 and AWQ files are **not** read — a
`.gguf` download will not work here. The chat models read text only. Gated
repositories need a token, either in the page's token box or with `--llm_hf_token`.

The four dense architectures are the same block with additions: `qwen2` puts a bias on
q, k and v; `qwen3` adds a per-head RMSNorm on q and k before RoPE; `gemma3_text`
adds that norm plus a norm on each side of the MLP and alternating sliding-window
layers. A checkpoint whose weights disagree with its own `model_type` is refused
rather than run — a `qwen3` without `q_norm`/`k_norm`, or a non-`qwen3` that has
them, is a mismatch worth stopping for.

| model | `model_type` | |
|---|---|---|
| Llama 3.x | `llama` | works |
| Qwen2 / Qwen2.5 | `qwen2` | works |
| Qwen3 0.6B – 32B, fp8 or w8a8 | `qwen3` | works |
| Gemma 3, text-only | `gemma3_text` | works |
| Qwen3.8-27B, hybrid with built-in speculative decoding | `qwen3_5` | works — EXL3, W4A8, W8A8 or fp8 |
| GLM-5.3-Flash, 151 GiB MoE | `glm5_next` | works — EXL3, on [several GPUs](#several-gpus-in-one-rig) or [several rigs](#several-rigs-over-the-network) |
| DeepSeek-V4.1-Flash, 377 GiB MoE | `deepseek_v41` | works — EXL3 or native FITQ v1 (`.fitq`), on [several GPUs](#several-gpus-in-one-rig) or [several rigs](#several-rigs-over-the-network) |
| Qwen3.8-Flash-Next | `qwen4_exp` | works — fp8, on one rig |
| OmniEVIE-4B, image / video / text search | — | works — see [Image, video and text search](#image-video-and-text-search-omnievie-4b) |
| Qwen3-30B-A3B and other Qwen3 MoE | `qwen3_moe` | refused — no expert routing |
| Qwen3-Next (80B-A3B and kin) | `qwen3_next` | refused — MoE *and* hybrid linear attention |
| Gemma 3, multimodal | `gemma3` | refused — use the text-only build |

The `pearl-ai` models are the ones that **also mine while they answer** — see
below. Any other checkpoint serves inference perfectly well and simply adds
nothing to the hashrate.

### The chat page

Everything is on one screen at <http://127.0.0.1:4020/>, and the same page is the
**Local AI** tab of the mining dashboard on port 4014:

- **Model & GPUs** — a dropdown of what is in your models folder, a checkbox for
  every card that can run a model (with **All GPUs**, **Auto** and **CPU**
  shortcuts and a running total of the VRAM you have checked), **Load** and
  **Unload**, and a readout of the state, which devices it is on, whether it is
  mining, and the context length. Check different cards and press **Load** to
  move the model without restarting bzminer.
- **Multi-GPU & Cross-Rig (LAN)** — the settings from
  [Several GPUs in one rig](#several-gpus-in-one-rig) and
  [Several rigs over the network](#several-rigs-over-the-network), a
  **Test First Peer BW** button that measures the link to the next rig, and
  **Start Worker** / **Stop Worker** to offer this rig's checked cards to another
  rig's model.
- **Download** — the two models above in a list, or any Hugging Face repo id typed
  in, with a box for a token if the repo is gated. It shows progress per file and
  **Cancel** stops it. A download resumes where it left off if it is interrupted.
- **Chat** — a system prompt, a temperature and a max-tokens box, and the answer
  streams in as it is written. Beside them it counts requests served and shows the
  live prompt and generation speed in tokens a second.

On port 4020 it is a page of its own, so the model can be opened without the
mining dashboard, and both can be open at once.

By default the page listens on `127.0.0.1`, so only that machine can reach it. To
open it to your network use `--llm_bind 0.0.0.0`, and be aware that anyone who can
reach the port can use the model and download models onto your rig — there is no
password on it.

### The API

The same port speaks the **OpenAI API**, so any tool or library that talks to
OpenAI can point at bzminer unchanged:

| endpoint | |
|---|---|
| `POST /v1/chat/completions` | a conversation in, a reply out |
| `POST /v1/completions` | raw text in, a continuation out |
| `GET /v1/models` | what is loaded right now |

Send `"stream": true` to have it stream back token by token. Set the base URL to
`http://YOUR_RIG:4020/v1` and the API key to **anything at all** — it is not
checked.

```bash
curl http://127.0.0.1:4020/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"hello"}]}'
```

A message's content can be plain text or OpenAI content parts. The chat models read
text only, so a part carrying an image, audio or a file is refused with an error
that names it, rather than quietly dropped: a client never gets an answer from a
model that did not see its picture. Images and video go to the
[search model](#image-video-and-text-search-omnievie-4b) instead.

**Serving several people at once** is `--llm_slots` (or the `BZ_LLM_SLOTS`
environment variable):

```bash
./bzminer --dmon --llm_model pearl-ai/Llama-3.1-8B-Instruct-pearl --llm_slots 16
```

It is worth more than it looks. Answering one token means reading every weight in
the model, so sixteen conversations answered together read them once for sixteen
tokens instead of sixteen times. The default is 1.

### Several GPUs in one rig

A model too big for one card runs across several. Name them, or check them on the
page:

```bash
./bzminer --dmon --llm_model /models/Qwen3.8-27B-exl3 --llm_device 0,1,2
```

- **Up to 16 cards, no NVLink needed.** The cards talk through system memory with
  compressed transfers, so a mining rig on **PCIe x1 risers** works. On a rig of
  three 8 GB cards on x1 risers, Qwen3.8-27B (EXL3) answers at 76–86 tokens a
  second.
- **Mixed cards are fine.** The model is shared out by each card's VRAM, so a
  12 GB and an 8 GB card, or a 16, a 12 and an 8, each get a fair part and the
  smallest does not run out. `--llm_tp_split` changes the rule: `bw` shares by
  memory bandwidth, `equal` evenly, or give the ratios yourself (`16,12,8`).
- **Layer by layer instead.** `--llm_pipeline true` (or **Layer Pipeline** on the
  page) gives each card a run of whole layers, which bzminer also does by itself for
  a model whose shape cannot be split evenly.
- **The big MoE models** — GLM-5.3-Flash and DeepSeek-V4.1-Flash — run on any
  number of cards, straight from the downloaded checkpoint with no preparation
  step. DeepSeek-V4.1 supports intra-rig tensor parallelism across 2, 4, or 8 GPUs
  for both EXL3 and native FITQ v1 (`.fitq`) checkpoints (with balanced rotated
  column-split MoE via `BZ_DSV41_MOE_TP=1`, live-verified direct PCIe/NVLink P2P
  VRAM all-reduce via `BZ_DSV41_P2P=auto`, automatic full-duplex pipelined CPU-L3
  AVX2 reduction via `BZ_DSV41_XCHG_MODE=auto` when P2P is unavailable, and
  INT8 wire compression via `BZ_DSV41_XCHG_WIRE=auto|i8|bf16`), and automatically
  switches homogeneous 4/8-GPU rigs on narrow `x1`/`x2` mining risers to an INT8
  multi-cohort speculative layer pipeline (`BZ_LLM_PIPELINE=1` / `BZ_LLM_TP=1`
  override). It limits startup weight read-ahead to 512 MiB and evicts uploaded weight shard pages from the Linux OS
  page cache (`BZ_LLM_EVICT_UPLOAD=1`) so a 200+ GiB checkpoint stays well within
  modest host RAM (e.g. ~3 GiB used on 32 GiB rigs). When spare VRAM is available, hot Engram rows
  are automatically cached on-GPU (`BZ_DSV41_ENG_VRAM_MB=auto`), and Linux host
  Engram page-cache growth can be capped with `BZ_DSV41_ENG_MAX_RAM_MB`.
  Point `--llm_engram_dir` at the original table files for on-demand reads.
  Linux checks a sample of Engram pages on SMB shares and queues cold reads.
  For sparse misses, try `BZ_DSV41_ENG_QUEUE=exact` to check individual pages
  and request just the missing ones. This takes extra work on warm tables.
  The Linux inference kit's `hold_engram.py` can keep the two files open
  through a restart so the SMB client can reuse cached pages. The OS can
  reclaim them. A local SSD avoids the network cost on the first read.
  Short prompts also skip index scoring when every compressed entry fits in attention.

For more DeepSeek context when the weights nearly fill VRAM, set
`BZ_DSV41_KV_HISTORY=managed` on CUDA devices with concurrent managed access.
The driver moves compressed attention history as needed. The default is
`device`. Choose `mapped` to keep this history in pinned host RAM. On two
96 GiB RTX PRO 6000s, eight 262,144-token slots used 1,780 MiB of managed
history per card and served an uncached 66,027-token prompt.

For DeepSeek-V4.1-Flash-1017 checkpoints that include `mtp.0..2` draft weights
(both EXL3 and native FITQ v1 `.fitq`), bzminer includes a **native in-process CUDA
DSpark MTP speculative drafter** (`BZ_DSV41_DSPARK=auto`, enabled automatically across
single-GPU, `TP=2/4/8`, and local `PP=2..8` multi-cohort pipelines when spare VRAM
permits, proposing up to 7 drafts for 1–2 sequences/cohort and 5 for wider batches,
with zero external Python server or TCP roundtrips). Set
`BZ_DSV41_DSPARK=mapped` on tight multi-GPU rigs (such as 2× 96 GiB) to keep the
MTP weights in pinned zero-copy host RAM while keeping only ~15–25 MiB of KV rings
and scratch in VRAM, `BZ_DSV41_DSPARK=0` to disable, or `BZ_DSV41_DSPARK_CONF`
(default `0.50`) to tune the confidence cutoff.

For repetitive output on DeepSeek-V4.1-Flash-1017 without MTP weights, try `BZ_DSV41_SPEC=5`
with `--llm_slots 1` when the full target is on one rig. It looks up up to five
possible next tokens in the current request and verifies each proposal with the
target. It is off by default. The benefit depends on the output, and changing
the verification batch width can change which token wins a close decision.

The experimental native DSpark peer can run the 1017 draft model on a separate
GPU while the complete target runs on one rig. Start the compatible
draft service on a trusted private network, set `BZ_DSV41_DSPARK_PEER=host:port`
and select a proposal cap with `BZ_DSV41_SPEC=1` through `7`. The draft
service uses five positions by default. For seven fixed proposals, start it
with `--draft-width 7 --fixed-depth` and set `BZ_DSV41_SPEC=7`. The default
feature encoding is FP16. `BZ_DSV41_DSPARK_WIRE=i8` reduces network traffic.
The peer receives token IDs and hidden states over unencrypted TCP. The
prototype drafts within the first 1,024 committed positions and the target
continues ordinary decoding beyond that point. The peer and its weights are
separate from the installed miner.

For a full 1017 target in a local layer pipeline without embedded `mtp.*` weights
(using context-lookup proposals or an external `BZ_DSV41_DSPARK_PEER`), set `BZ_DSV41_PP_SPEC=1`
with `BZ_DSV41_SPEC=1` through `7`, `--llm_pipeline true`, `--llm_slots 1`
and `--llm_pp_pipe false` (checkpoints with `mtp.0..2` enable multi-slot pipelined
local verification automatically). With a DSpark peer, place layers 37 through 39 on
the final target GPU. The verifier commits the accepted prefix on each GPU.
On two RTX PRO 6000s with a 20/20 layer split and a remote RTX 5070 Ti,
counting rose from about 97 to 222.5 wall tok/s with identical output. The same
drafter reached 325.8 wall tok/s on those two target GPUs in tensor parallel.
Changing the verification batch width can alter close greedy decisions.

For a 1017 target split across two rigs, run one LAN worker and enable
`BZ_DSV41_LAN_SPEC=1` and `BZ_DSV41_SPEC=7` on both processes. Use one
slot, at least eight rows and eight sampled heads, and `--llm_pp_pipe false`
on the coordinator. With native DSpark, put layers 37 through 39 on the
worker and set its `BZ_DSV41_DSPARK_PEER` to the drafter address. Start the
one-client drafter with `--allow` set to the worker IP. For a dedicated
connection, `--idle-timeout 0` lets it wait through a slow target load.
The worker and coordinator verify and commit each accepted prefix.

With one serving slot, run `serve_dspark.py` on the draft host. For two to
eight independent slots, use `serve_dspark_batch.py` on that host. To test
five proposals with eight clients, set `BZ_DSV41_SPEC=5`, `BZ_DSV41_HEADS=64`
and `BZ_LLM_MTP_BATCH=8` on the target. Each slot needs one sampled row for
its seed plus one per proposal. To overlap drafting and verification when
all eight slots are active, set `BZ_DSV41_DRAFT_COHORTS=overlap`. The target
verifies four requests while the peer drafts for the other four. On two RTX
PRO 6000s with a remote 5070 Ti, this raised eight-client counting from
929–954 to 1,376 output tok/s. It also improved coding throughput and slowed
prose. Each new request starts with its own draft history. On the same eight-slot
service, `BZ_DSV41_OVERLAP_MIN_LIVE=4` also enables overlap at four concurrent
requests. The default threshold is eight.

For four concurrent requests, set `BZ_DSV41_OVERLAP_MIN_LIVE=4`,
`BZ_DSV41_SPEC=7` and `BZ_DSV41_HEADS=64` with overlap enabled. The optional
Linux DSpark peer's `serve_auto_width.py` adapts automatically with the default
`--single-width 7 --multi-width 5`. When two pairs alternate, it starts at five
and tries seven if the target accepts most of the proposals. It returns to
five if verified progress per second fails to improve. Use `--pair-five` or
`--pair-seven` to force a choice for two active lanes. Larger groups use five.
For a dedicated target, `--idle-timeout 0` keeps the peer connection open
between requests. The tested peer also used `--single-grouped --single-fast`
with the kit's grouped projection patch.

Set `BZ_DSV41_DSPARK_WINDOWED=1` on both the multi-slot 1017 target and the
v2 draft peer to continue drafting after 1,024 positions. They retain recent
features for the model's sliding attention window. On a 1,395-token prompt,
the two PROs and remote Ti returned the same 399-token count at 188 wall tok/s
with this option and 117 tok/s in both control runs.

For Qwen3 checkpoints with the standard thinking switch, chat requests can pass
`"chat_template_kwargs":{"enable_thinking":false}` to start the answer after an
empty reasoning block. These checkpoints use a system message only when the
request supplies one or calls for tools.

When requests arrive together, set `BZ_LLM_BATCH_JOIN_US=2000` to give an idle
multi-slot server up to 2 ms to collect the first batch. A full batch starts
immediately. The default is zero, single-slot serving never waits, and active
decoding continues at its normal pace.

For a tensor-parallel Qwen model on GPUs connected by narrow PCIe links, try
`BZ_LLM_TP_WIRE=i8`. This compresses the activations exchanged between GPUs
on the same rig. The default exchange uses BF16. Compare representative
answers and latency on your cards because the extra rounding can change text.

For block-scaled FP8 models such as Qwen3-14B-FP8, set
`BZ_LLM_FP8_GEMV_M4=1` on each SM120 rig to use the specialized projection
when four rows run together. In a two-rig 32/8 layer split, this raised
eight-client counting throughput from 438.91 to 472.31 aggregate tokens
per second with the same answers. The option is off by default.

### Several rigs over the network

A model too big for one rig is split across several, over ordinary **1 Gb
Ethernet**, Windows and Linux mixed. Each rig runs its own share of the layers on
its own cards and passes the result to the next rig. One rig is the
**coordinator**: it serves the page and the API. The others are **workers**.

**1. Start each worker** with the layers it owns (`--llm_pp_layers`, first and
one past the last) and the port it listens on. **Start Worker** on that rig's page
does the same.

```bash
# worker 1 (192.168.1.246, RTX 3090 24 GB): layers 34 to 60
./bzminer --dmon --llm_model /models/llama33-70b-w8a8 \
  --llm_device 0 --llm_pp_layers 34,61 --llm_pp_worker 0.0.0.0:18080

# worker 2 (192.168.1.26, RTX 5070 12 GB + RTX 5060 Ti 8 GB): layers 61 to 79
./bzminer --dmon --llm_model /models/llama33-70b-w8a8 \
  --llm_device 0,1 --llm_pp_layers 61,80 --llm_pp_worker 0.0.0.0:18080
```

**2. Start the coordinator** with the first layers and the workers in order:

```bat
:: coordinator (Windows, RTX 5090 32 GB): layers 0 to 33, serves the page and API
bzminer.exe --dmon --llm_model D:\models\llama33-70b-w8a8 ^
  --llm_device 0 --llm_pp_layers 0,34 ^
  --llm_pp_peers 192.168.1.246:18080,192.168.1.26:18080 ^
  --llm_lan_wire i8 --llm_slots 12 --llm_ctx 2048
```

The same coordinator in `config.txt`:

```json
{
  "llm_model": "D:/models/llama33-70b-w8a8",
  "llm_device": "0",
  "llm_pp_layers": "0,34",
  "llm_pp_peers": "192.168.1.246:18080,192.168.1.26:18080",
  "llm_lan_wire": "i8",
  "llm_pp_pipe": true,
  "llm_slots": 12,
  "llm_ctx": 2048
}
```

- **A worker needs only its own part of the model on disk**: its safetensors
  shards plus `config.json`, `tokenizer.json` and `model.safetensors.index.json`.
  A DeepSeek-V4.1 worker with no Engram layers skips the 189 GiB Engram tables.
  When every worker says which layers it has, the coordinator follows them, with no
  `--llm_pp_split` needed.
- **Set `--llm_slots` to at least twice the number of rigs.** With one request at
  a time only one rig works at once; with several, every rig works on a different
  request at the same moment.
- **Leave `--llm_lan_wire` at `i8`.** It halves the traffic between rigs against
  bf16 without changing the answers. Test a link with **Test First Peer BW** on the
  page.
- **Make the Windows rig the coordinator** in a mixed cluster. Every connection
  then goes out from Windows, so no inbound firewall rule is needed.
- **Keep worker ports on your own network.** Like the page, they have no password.

Measured over 1 Gb Ethernet:

| model | rigs | one request | many requests |
|---|---|---|---|
| Llama-3.3-70B W8A8 (68 GiB) | 3: RTX 5090, RTX 3090, RTX 5070 + 5060 Ti | 13.2 tok/s | 122 tok/s (12 at once) |
| GLM-5.3-Flash EXL3 (151 GiB) | 4: RTX 5090, RTX PRO 6000, RTX 6000 Ada, RTX 3090 | 40.2 tok/s | 494 tok/s (32 at once) |
| DeepSeek-V4.1-Flash EXL3 (377 GiB) | 4: RTX PRO 6000, CMP 170HX on PCIe x1, RTX 6000 Ada, RTX 3090 | 35.3 tok/s | 268 tok/s (16 at once) |

### Image, video and text search (OmniEVIE-4B)

**OmniEVIE-4B** (`tencent/OmniEVIE-4B` on Hugging Face) is a search model, not a
chat model. Load it like any other model:

```bash
./bzminer --dmon --llm_model /models/OmniEVIE-4B
```

The page then shows **Search** instead of the chat. Drop, choose or paste images,
videos and text files, or type a document; each is read once. Then search with
text, an image, or both, and every document is ranked by how well it matches.
Videos are sampled into frames in your browser, 2 a second and up to 32 by default.
The results stay in your browser tab, nothing is stored on the rig, and a reload
forgets them. Inside the mining dashboard requests are limited to 256 KiB, so large
images are scaled down to fit; open port 4020 directly for full resolution.

- **It needs one Blackwell card** (RTX 50 series or RTX PRO Blackwell) with about
  13 GiB free. It was tested on an RTX PRO 6000; other cards are refused when it
  loads.
- **Pearl keeps mining** the card between searches, as it does between chat
  requests.
- **The API** is vLLM's: `POST /pooling`, `POST /v1/embeddings` and
  `POST /tokenize` on port 4020. Images go in as `data:` URLs (PNG or JPEG), and
  videos as frames you have already sampled; URLs are never fetched. The chat
  endpoints answer with an error while it is loaded.
- **Against vLLM 0.34** on an RTX PRO 6000, at 1, 16 and 64 requests at once,
  bzminer answered a single request 1.38–2.31 times sooner and served 1.11–1.39
  times as many items a second under load.

### Mining Pearl at the same time

A card can mine Pearl and serve a model at once, and **it needs no configuration**
— run both and bzminer handles it. Pearl mines on the whole card between requests
and stands down for the moment each request is being answered, so answers stay
fast and the card earns whenever nobody is asking it anything.

What that costs depends entirely on how busy the model is. Roughly, against what
the same card mines with no model on it:

| how busy the model is | hashrate you keep |
|---|---|
| model loaded, nobody using it | very nearly all of it |
| a few conversations, pauses between turns | around three fifths |
| busy — two dozen conversations | around a third |
| saturated, never idle | none |

Your own numbers will depend on the card, the model and how long the answers are.

Zero at saturation is expected rather than broken: there are no gaps left to mine
in. A rig that wants hashes regardless can keep mining through requests with
`BZ_PEARL_GEMM_NO_BUSY_GATE=1`, at the cost of slower answers, and
`BZ_LLM_SM_PARTITION=<n>` splits the card instead — `n` of its multiprocessors to
the model, the rest to Pearl, so both run continuously.

`--llm_mine true` is a different and more experimental thing: it mines the model's
own arithmetic while it is inferring. It is **off by default and should stay off**
— it earns very little and costs tokens, and on a lightly loaded rig it mines
nothing at all. The behaviour described above is what earns, and it is on either
way.

### From the console

The model is **not a device**, so it has no row on the dashboard, no hashrate and
no sensor column. It reports itself as log lines instead, and every
[console output mode](#console-output-modes) shows them — `tui`, `log`, `monitor`
and `device` all work the same way here. `--dmon` is simply the mode that mines
nothing, which is what you want on a machine that only serves.

While the model is being used it prints one line every five seconds, and nothing
at all while it is idle:

```
2 running, 1 queued | prompt 15.4k tok/s, gen 340 tok/s | KV 18% of 3072 pages
```

That is how many conversations are being answered and how many are waiting, how
fast it is reading prompts and writing replies, and how full the context cache is.
When traffic stops it prints one more line with the number of requests served.

### Every LLM option

| option | what it does |
|---|---|
| `--llm_model <x>` | the model to load: a folder in the models dir, a path, or a Hugging Face repo id. Naming one turns the server on |
| `--llm_enabled` | turn the server on with no model chosen |
| `--llm_models_dir <dir>` | where models are kept (default `models`) |
| `--llm_port <n>` | the page and API port (default `4020`) |
| `--llm_bind <addr>` | the address to listen on (default `127.0.0.1`) |
| `--llm_device auto\|cpu\|<list>` | which cards to use. `auto` picks the first that can; a list such as `0,1,2` splits one model across those cards (see [Several GPUs in one rig](#several-gpus-in-one-rig)) |
| `--llm_ctx <n>` | how much conversation the model can see, in tokens (default `4096`) |
| `--llm_slots <n>` | how many conversations are answered together (also `BZ_LLM_SLOTS`) |
| `--llm_tp_split auto\|equal\|bw\|<ratios>` | how a model is shared between cards in one rig (default `auto`, by VRAM) |
| `--llm_pipeline <bool>` | give each card whole layers instead of sharing every layer (default `false`) |
| `--llm_pp_peers <list>` | on the coordinator: the worker rigs, `host:port`, in order (see [Several rigs over the network](#several-rigs-over-the-network)) |
| `--llm_pp_worker <host:port>` | run this rig as a worker, listening on that address (e.g. `0.0.0.0:18080`) |
| `--llm_pp_layers <first,end>` | the layers this rig runs, first and one past the last; shards outside them need not be on disk |
| `--llm_pp_split <counts>` | layers per rig, in order, instead of what the workers report |
| `--llm_lan_wire i8\|bf16\|h4\|f32` | how activations are packed between rigs (default `i8`) |
| `--llm_pp_pipe <bool>` | keep every rig busy on a different request (default `true`) |
| `--llm_engram_dir <dir>` | where DeepSeek-V4.1's Engram tables are, if not beside the model |
| `--llm_served_name <name>` | the model name requests use and answers carry (default: the folder's name) |
| `--llm_threads <n>` | CPU threads, for `--llm_device cpu` |
| `--llm_hf_token <t>` | a Hugging Face token, for gated repositories |
| `--llm_mine <bool>` | mine the model's own arithmetic while inferring (default `false`; leave it) |

All of them work in `config.txt` too, written at the top level:

```json
{
  "llm_model": "pearl-ai/Llama-3.1-8B-Instruct-pearl",
  "llm_models_dir": "D:/models",
  "llm_device": "0",
  "llm_ctx": 8192
}
```

A flag on the command line beats the same key in the file.

## Earnings

bzminer estimates what each card earns a day and what is left after electricity.
It knows the card's hashrate and power, and looks up the coin's price, network
difficulty and block reward every three hours. The
[profit guide](https://www.bzminer.com/guides/earnings/) walks through all of it.

```bash
./bzminer -a pearl -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET --electricity-cost 0.13
```

### Where to see it

- The mining table gets a **profit/day** column, with the rig's total below it.
- Press **`o`** for the **`earnings`** screen: revenue, power cost and profit per
  card, a day and since the start, energy used, and each coin's price, difficulty
  and block reward.
- The `device` screen shows the same for one card.
- The web dashboard has an **Earnings** tab, and a profit column under **Mining**.
- **Saved sweeps** in the dashboard's **OC Sweep** tab shows every overclock past
  sweeps tried, with the profit of each.

Revenue is the coins the card finds in a day times their price, after the dev fee and
your pool fee. Power cost is the power the card reports for 24 hours. Profit is
revenue less power cost.

### Options

| Option | What it does |
|---|---|
| `--electricity-cost` | Your price per kWh. Without it bzminer shows revenue instead of profit. The sample scripts come with `0.13`: put your own there. |
| `--currency` | Currency for prices and for `--electricity-cost`, default `USD`. |
| `--earnings-interval` | Minutes between lookups, default 180. At least 30, so a farm does not overload the sites that publish the figures. `0` turns the lookups off. |
| `--earnings-coin` | The coin you mine when several share the algorithm, such as `rvn` for `kawpow`. bzminer also recognizes the coin's name in the pool address. Separate several with commas. |
| `--pool-fee`, `--psu-efficiency` | Percentages to take into account. Defaults: no pool fee, 100% efficiency. |
| `--coin-price`, `--coins-per-th`, `--revenue-per-th` | Your own figures in place of the looked-up ones, for a run with one algorithm. |

In `config.txt` the prices and fees are shared with the OC sweep:

```json
{
  "sweep": { "electricity": 0.13, "currency": "USD", "pool_fee": 1, "psu_efficiency": 92 },
  "earnings": { "interval": 180, "coin": "rvn" }
}
```

On Hive OS and mmpOS, put `--electricity-cost 0.13` in the extra arguments.

### Which coins

`--list-coins` shows the coins bzminer can price. These algorithms are shared by
several, so name yours with `--earnings-coin` unless the pool address does:

| Algorithm | Use one of |
|---|---|
| `kawpow` | `rvn`, `xna`, `neox`, `mewc` |
| `ethash` | `ethw`, `octa` |
| `randomx` | `xmr`, `zeph` |
| `cn/gpu` | `ryo`, `ccx` |

Some cards show power cost but no revenue. Warthog pays for GPU and CPU together,
and MoneroOcean's algorithm switching picks the algorithm itself and pays in Monero.
For a coin that is not listed, such as Zecnero, give `--revenue-per-th`.

### Good to know

- These are estimates, not your pool balance: luck moves real payouts up and down.
- Only the power the cards report is counted, not the rest of the PC.
- The totals start at zero with each run.
- Figures come from WhatToMine, or the BitcoBoost explorer and NonKYC for BCBO, and
  exchange rates from Coinbase. A lookup sends no wallet, worker name or hardware
  details, and uses your [SOCKS5 proxy](#mining-through-a-socks5-proxy) if you set one.
- The last figures are kept in `coin-prices.txt`, so restarting does not look them up
  again. A failed lookup keeps the earlier ones and is tried again after 10 minutes.

## Console output modes

Five screens, all compiled in, all showing the same run. Press **`o`** to cycle
through them, or start on one with **`-o <name>`** (`--output` in full).

| screen | what it shows |
|---|---|
| [`tui`](#tui--the-dashboard) | boxed dashboard: devices, shares, pool state, scrollable log pane. **The default whenever there is a terminal** |
| [`earnings`](#earnings) | the same dashboard with what each card earns and costs in place of the mining tables |
| [`log`](#log--the-scrolling-log) | plain scrolling log, with the device table reprinted every 30s. **The default when output is redirected** |
| [`monitor`](#monitor--the-sensor-table) | one dense sensors table, `nvidia-smi dmon` style, redrawn in place |
| [`device`](#device--the-hardware-inspector) | full-screen hardware inspector: one page per device, every sensor it publishes |

Three ways to choose one, all naming the same screen:

```bash
./bzminer -o monitor ...        # start on it
```
```json
{ "output": "monitor" }
```
```
c  →  output monitor            # switch live, from the console command line
```

`o` cycles from wherever you are, `d` jumps straight to the device page, and `Esc`
comes back from it.

**If you pipe or redirect bzminer's output it defaults to `log` on purpose** — a
full-screen dashboard sent to a file is just a file full of cursor codes, so that
is what mining OSes get without asking. An explicit `-o tui` is still obeyed;
the fallback only applies when you have not named a screen. `--color` /
`--no-color` overrides the terminal detection for colour specifically.

Every screen is a plugin. In the **full** build all of them are compiled in and there
is no way to remove one from the `o` cycle; in the **lite** build they are files in
`plugins/`, so deleting `out_monitor.so` removes `monitor` from the rig entirely.
The web dashboard is the same plugin story and *does* have a switch —
`http_enabled=false` — because it is a listening socket rather than a screen.

### Refresh rates

How often each screen redraws is separate from how often the engine *publishes*
data. The web dashboard and the metric history want that fast; a human reading a
table does not.

```bash
--interval 1000              # the underlying data rate for every screen and the web UI
--tui-interval 400           # 'tui': repaint the dashboard every 400ms
--log-table-interval 30000   # 'log': reprint the device table every 30s (0 = every snapshot)
--device-interval 1000       # 'device': that page's own clock (unset = --interval)
--hashrate-window 30         # seconds the reported hashrate averages over
```

`--hashrate-window` is a different kind of thing from the four above it: they
decide how often a number is *drawn*, it decides what the number *is*. A GPU's
hash counter advances one batch at a time, so an un-averaged rate reads 0, 0, 0,
BURST, 0 — the window is what makes it a rate. Raise it for a calmer number on a
bursty rig, lower it to see an intensity or thread change take effect sooner. The
`avg` figure is unaffected; that is always since start.

`i` / `I` steps the refresh rate up and down live, through round numbers.

### `tui` — the dashboard

The default screen, and the one that shows what the program is doing: a hardware
box, an algorithm box per pool, and a log pane underneath.

Two tables, two column settings, because they answer different questions:

```bash
--device-columns free,total,core,mem,fan,power,temp
     # the HARDWARE box. Same vocabulary as --metrics: single names, sensor
     # groups, or any vendor metric key this rig emits.

--mining-columns id,cfg,tbs,shares,eff,profit,poolhr,hr,status,poolinfo
     # the ALGORITHM box. Its own closed vocabulary:
     #   id name cfg shares accepted rejected pending stale errors
     #   eff profit poolhr hr avghr power temp fan core mem tbs status poolinfo
```

`bzminer --list-columns` prints every name all three tables accept on *your*
machine, vendor keys included.

Worth knowing about five of them:

- **`cfg`** says how each device is *configured*, as opposed to what it is doing:
  `i64` is a GPU at intensity 64, `i0` a GPU on auto, `t16` a CPU mining on 16
  threads. The quickest way to confirm a setting actually took.
- **`tbs`** is the *measured* average time between shares found — what a device
  delivers, as opposed to the `est. tbs` its difficulty predicts.
- **`profit`** is what the card earns a day after electricity, or `rev/day` without
  an electricity price. See [Earnings](#earnings). Unless you list it yourself, the
  column only appears once the coin's price is known.
- **`poolhr`** adds up the work represented by accepted user shares and divides
  by uptime. The percentage below it compares that rate with the recent
  **`hr`**. Add **`avghr`** to compare both rates over the whole run. A pool's
  website may use a different time window. Check the share count as well.
  At a fixed 9.01 PH per share, a 48.5 TH/s Pearl card expects about 23 shares
  in 71 minutes. Two fewer shares move the estimate down by about 4.2 TH/s.
- **`poolinfo`** is the pool's own column: height, difficulty, estimated time
  between shares and latency, one per row. Warthog leaves it out by default
  because its status column carries the rig summary and wants the width; name it
  explicitly to get it there too. Drop it and those four pack into `status`
  instead; drop `status` as well and the per-device status text goes with them.

**The log pane scrolls.** Mouse wheel, `Up`/`Down`, `PageUp`/`PageDown`, `Home`
and `End`. While you are scrolled up the pane holds still — new lines keep
arriving behind it rather than dragging the text out from under you — and the bar
says `held N up  [End] live` so a frozen pane is never mistaken for a stalled
miner. `End` returns to following the newest line.

**Selecting and copying text keeps working too.** Scrolling and selecting are
separate actions, and where the terminal can serve both bzminer never takes the
mouse: it asks the terminal to turn wheel ticks into key presses instead. That
covers every Linux and macOS terminal, and on Windows every modern one — Windows
Terminal, VS Code, ConEmu. Drag out a log line to paste into a bug report while the
wheel still scrolls the pane. The old Windows console window (`conhost`, still the
default on Windows 10) is the exception: it cannot translate wheel ticks and hands
a program the wheel only with its own quick-edit selection switched off, so there
the two really are exclusive — and the wheel wins. Run bzminer under Windows
Terminal and have both.

In `--dmon` the tui drops the mining boxes and shows the sensors table instead, so
it stays the screen that shows what the program is doing.

### `log` — the scrolling log

A plain scrolling log: one coloured line per event, with a compact device and pool
table reprinted every 30 seconds (`--log-table-interval`, `0` for every snapshot).
Nothing repaints in place, so it is what redirection, `journald`, and mining-OS
log windows want — and it is what they get automatically.

Every line carries its level in that level's colour: `[error]` red, `[warn]`
yellow, `[debug]` light blue, `[network]` purple, `[trace]` dark grey. Info is
untagged on purpose — it is what a normal run is made of.

```bash
--log-level info          # network | debug | info (default) | warn | error
-v, -vv, -v2 …            # one step more verbose each
-q, -qq, -q2 …            # one step quieter each
```

`+` and `-` move the level live, on any screen. `--log-level network` prints the
raw stratum traffic, which is the fastest way to settle an argument with a pool
about what was actually sent; `--log-wire-max <n>` elides fields longer than *n*
characters in those lines so a Pearl share's ~140 KB proof does not bury the
frames either side of it (`0` = raw).

There is **always a file log**, whichever screen you are watching, and it holds the
same lines *and* the periodic tables:

```bash
--logfile rig1.log            # name/path (default bzminer.worker.log)
--logfile-level debug         # pin the FILE's level; empty = follow the screen, live
--logfile-mode timestamp      # append (default) | overwrite | timestamp
```

`--log-level info --logfile-level debug` is the useful pair: a readable screen and
a file worth sending to support.

`--internal-log` additionally shows developer lines — kernel tile shapes, operand
layouts, per-share prover timings. They are for whoever wrote the kernel, not
whoever is running it, so they are off at every user level, and this is the only
way to reach `trace`.

### `monitor` — the sensor table

The sensors, dense: one in-place table, no boxes, in the spirit of `nvidia-smi
dmon`, with a small log pane at the bottom. It is available while mining as well
as in `--dmon`.

```
   #  device                      used     free    util  memutil    core     mem    temp  memtemp     hot
   0  AMD Radeon RX 9070 XT       4.1G    11.9G      8%       3%      75      96     52C        -     55C
   1  AMD Ryzen Threadripper P       -        -      0%        -    2501       -       -        -       -
   2  NVIDIA RTX 6000 Ada Gene    1.2G    46.8G      0%       0%     210     405     37C      41C       -
  total power 26W
```

`-` means the metric is not available — CPU temperatures without an elevated
driver, for instance. Columns are `--metrics`:

```bash
./bzminer --dmon --metrics temps,powers,clocks
./bzminer --dmon --metrics all
./bzminer --metrics ?                          # everything selectable on this machine
```

Groups (`temps`, `clocks`, `powers`, `fans`, `volts`, `currents`, `pcie`,
`memory`, `timings`, `utilization`, `counters`, `performance`, `all`) expand to
every sensor of that kind the machine actually reports; single names
(`memused`, `memfree`, `memtotal`, `util`, `memutil`, `core`, `mem`, `temp`,
`memtemp`, `hotspot`, `power`, `fan`) and raw vendor keys (`pcie.tx`,
`temp.vr_core`) work too. Unset gives you
`memused,memfree,util,memutil,core,mem,temp,memtemp,hotspot`.

Every tick, each device's selected metrics also go through the log system, so they
scroll in the log pane, land in the log file, and survive a switch to another
screen:

```
[metrics] dev 2 (c1:0) RTX 6000 Ada Generation: used=1.2G free=46.8G util=0% core=210 mem=405 temp=37C
```

`dev N` is the row number — a position, not an identity, since the list is ordered
by sensor-backend priority and a CPU can sit between two GPUs. `(c1:0)` is the PCI
id, which does not move, and is what the `oc` command takes.

This screen can also write **its own** file, separate from the miner log, and only
while it is the screen being viewed:

```bash
--monitor-logfile sensors.txt
--monitor-logfile-mode timestamp     # append (default) | overwrite | timestamp
```

One block per sample. A rolling appended miner log can sit beside a timestamped
file per monitoring session, which is why the two have separate settings.

### `device` — the hardware inspector

A full-screen page answering *what is this device*, for every device in the
machine — GPUs that are mining, GPUs that are not, and the CPU. A selector table
on top, a scrollable detail page below: identity, firmware, board, PCIe link,
memory type and lockable clocks, DRAM timings, and every sensor the driver
publishes.

Press **`d`** from any screen to get here, `Esc` to go back.

```
--------------------------------------------- devices ----------------------------------------------
|  # | pci   | device                                   | arch         | memory          | link    |
|  0 | 29:0  | GeForce RTX 4070 Ti SUPER                | Ada Lovelace | 15.99 GiB       | Gen4 x16|
| ▸1 | 26:0  | Radeon RX 6800 XT                        | gfx1030      | 15.98 GiB GDDR6 | Gen4 x16|
|  2 | 255:0 | AMD Ryzen 5 3600 6-Core Processor        | 6c/12t       | 31.93 GiB DDR4  | --      |
---- 11:45:22 ------------------------------------------------------------------ [<-/->] device ----
```

Its own keys, on top of the shared ones:

| key | |
|---|---|
| `←` / `→` | previous / next device, wrapping — **and aims the tuning keys at it** |
| `↑` / `↓` / wheel | scroll the detail page |
| `PgUp` / `PgDn` / `Home` / `End` | scroll by a screenful, or to the ends |
| `a` | compact ↔ **every** available sensor |
| `/` | filter rows by substring (Enter keeps it, Esc clears) |
| `Esc` | back to `tui` |

`[a]` is opt-in because NVIDIA publishes well over a hundred readings on a modern
card. Sensors are bucketed by category in the same taxonomy and order the web
dashboard uses, so a card's page and its browser card group identically.

Three flags point it at a device with nobody at the keyboard:

```bash
--device-select 1        # open on that row (and aim the tuning keys at it)
--device-metrics all     # start with every sensor shown
--device-interval 2000   # this page's refresh, in ms
```

It refreshes on its own timer and does **not** wait for mining snapshots —
everything on it comes from the hardware inventory — so a monitoring-only run, a
run between pools, and a run whose algorithm publishes nothing all keep it ticking.

**The selection is the overclock target.** Moving the caret with `←`/`→` aims
`g`/`G`, `l`/`L`, `m`/`M`, `k`/`K` and `w`/`W` at the card you are looking at, and
`n` moves the caret as well as the target — the two cannot disagree. Selecting the
CPU leaves the aim on the last card, since there is nothing on a CPU to tune.

Also useful here: a **memory-clock lock is only accepted at one of a card's
discrete states**, so the memory group lists them — `405, 810, 5001, 10251,
[10501]` — with the state the card is currently running in brackets. "Why is
memory at 810" is the question that sends someone to this page.

## The web dashboard

Served at **<http://127.0.0.1:4014/>**, and it is the same data the console shows:
per-device hashrate, shares, pool state, every sensor, and the overclock controls.

```bash
--set http_port=8080            # different port
--set http_address=127.0.0.1    # this machine only (the default, 0.0.0.0, is the whole LAN)
--set http_enabled=false        # off
```

By default every machine on your network can open it, and **there is no password on
it**. Set `http_address=127.0.0.1` to keep it to the rig, or put it behind something
you trust.
In `--dmon` it is forced on, because in that mode it is the point.

The main tabs, with a poll-interval selector (0.5s / 1s / 2s / 5s / off):

- **Monitoring** — a card per GPU (usage, core/mem/hotspot temp, power, fan,
  clocks vs. rated, PCIe gen×width and TX/RX, GDDR timings), grouped advanced
  sections for fan RPM, core and rail voltage, rail power/current, engine utilization, PCIe
  errors and performance limits; an lstopo-style CPU topology map with
  Utilization/Temperature and Boxes/Tree toggles; per-DIMM RAM cards with a
  temperature graph; and storage volumes. **Click any metric to chart it over
  10m / 1h / 1d.** "Show all metrics" reveals every vendor sensor as a graphable
  tile; histories are collected even while the tiles are hidden.
- **Mining** — per-device hashrate, accepted/rejected/pending shares, temps and
  power, and the pool/rig summary, pushed live over a WebSocket.
- **Earnings** — [revenue, power cost and profit](#earnings) per card and for the rig,
  the coin's price, difficulty and block reward, and how the numbers are worked out.
- **OC Sweep** — [find a card's best overclock](#find-a-mining-overclock-with-an-oc-sweep)
  while it mines. **Saved sweeps** lists every sweep on the rig. Open one to see
  every OC it tried, its charts and its winners, and to apply one of them.

Overclocking from the dashboard goes through the same implementation as the
console and the command line, so the three cannot disagree. Press **Tune** on a
GPU card:

- The knobs come in groups — **Power & clocks**, **Voltage**, **Fan** — and only
  the ones that card supports are shown. Hover a name for what it does. A knob
  bzminer cannot use says why in its place (most often: not running as
  administrator/root).
- The power limit has a slider; a memory lock offers the clocks the card will
  actually hold.
- An edited box turns amber and the panel counts the changes not applied yet.
  **Apply** (or Enter) sends only what you changed; **Discard changes** puts the
  card's values back. Apply stays greyed out while something is invalid and says
  what.
- **Fan** is three buttons: **Auto** (the card's own control), **Fixed** (a
  slider), or **Target temp** — tick core, memory and/or hotspot, give each a
  target °C and a fan range, and set **Response** from gentle (quiet, slow) to
  aggressive (reacts fast, holds the temperature tighter). The line beside the
  heading says what the fan is doing right now.
- **All N GPUs** sends the same values to every card on the rig.
- **Copy for config.txt** copies the card's current settings as a `devices`
  entry, because live changes last only until a restart or an algorithm switch.
- **Reset to stock** asks first, then puts every knob and the fan back.

**Start, pause and stop the miner over HTTP** — `POST /api/mining` with
`{"action":"start"}`, `"pause"` or `"stop"`.

- **pause** parks the mining threads and keeps everything else: device memory,
  the pool connection, the dev-fee clock. Starting again picks up the next job
  with nothing to rebuild. It is the same state the `p` hotkey toggles.
- **stop** tears the session down — threads joined, device memory handed back,
  pools disconnected — and the rig stays up serving telemetry and this API.
  Starting from stopped rebuilds it, and costs whatever a cold start costs on
  that algorithm; a DAG is minutes.
- `GET /api/mining` reads the state back (`mining` / `paused` / `stopped`).

Asking for the state a rig is already in is a success, so a farm controller can
stop twenty rigs without tracking which were already stopped. Share counters and
uptime survive both. **There is no password on this** — the same exposure as
`/api/oc`, so set `http_address=127.0.0.1` unless something in front of it
authenticates.

JSON, for scripting or your own dashboard:

| endpoint | |
|---|---|
| `/api/snapshot` | everything: devices, pools, hashrate, shares, earnings and coin prices |
| `/api/stream` | the same, pushed as it changes (WebSocket) |
| `/api/gpus`, `/api/metrics`, `/api/topology`, `/api/ram`, `/api/storage` | hardware detail |
| `/api/oc` | read and apply overclocks |
| `/api/sweep/runs` | the saved OC sweeps; add `/run-<id>` for one with every trial |
| `/api/mining` | read the mining state, or start / pause / stop it |
| `/status` | the shape other mining dashboards expect |
| `/hive_status` | HiveOS |

## Utilities

The **Utilities** section of the dashboard sidebar collects the tools that act
on the machine rather than on the mining job: measurements of the hardware,
the unlock suites for the cards that need one, and the host controls. Every
page shows its prerequisites beside the actions it cannot run, and says why.
The dashboard is on port 4014 by default - open **<http://localhost:4014>**
on the rig.

| Page | What it does |
| --- | --- |
| **CMP 170HX** | Reports the running NVIDIA driver release, board identity, reported VRAM, BAR1 aperture, PCIe link speed and current and pending ECC state for each CMP 170HX. Save a baseline before a driver change and open the page again to see what moved. |
| **CMP Unlocker** | Reports what is unlocked on every NVIDIA CMP card on the rig, and installs or removes the unlock suite that restores the capabilities the firmware holds back: VRAM geometry, PCIe Gen2, ECC, the full BAR1 aperture, the JTAG and profiling masks, the product name and the CMP SKU flag. It also installs or removes the **kernel unlock**, a patched NVIDIA driver module that opens the framebuffer geometry while GSP boots - the only route to the full geometry. |
| **CMP 90HX**, **CMP 100–210** | The same readings for the other CMP SKUs, and the compute unlock where one exists. |
| **BC-250** | The AMD BC-250: unlock the additional compute units (24 → 40), or restore the factory mask. |
| **NVIDIA Tensor Cores** | Measures dense matrix-instruction throughput on a chosen CUDA GPU - FP16 with FP16 accumulation as a reference, plus FP16, BF16 and TF32 with FP32 accumulation. Each result is the median of five GPU-timed launches, and the kernel's accumulator outputs are checked. |
| **Tensor Unlock** | Lifts the GeForce rate cap: RTX 20/30/40 cards run FP16, BF16 and TF32 with FP32 accumulation at about half the rate of the same silicon sold as a professional card. On Linux this builds a kernel module and arms it for the next boot, and the page shows what the change did by measuring the rates before and after. On Windows the upstream work is a UEFI application, so there is nothing to install: the page reports whether the host meets its requirements (Secure Boot off, BitLocker not protecting a volume, a FAT32 removable drive, exactly one covered card) and carries the procedure. |
| **Bandwidth** | Measures host-to-device and device-to-host transfers on one GPU. |
| **VRAM Test** | Writes and verifies a 64 MiB device allocation and reports any mismatched byte. It covers that allocation only. |
| **Processes** | Lists host processes with their CPU and memory use, and can end one. It also lists the NVIDIA driver packages the host's repositories offer, so a driver can be installed from the same page. |
| **System** | Schedules a reboot of the rig, and carries the same driver-package list. |

### Using them

- **Stop mining first.** Stop releases the mining GPU contexts; Pause keeps
  them allocated. A hardware action or a GPU test that runs against a live
  mining context either measures the wrong thing or fails outright.
- **The host controls are off by default.** Set `BZMINER_WEB_ADMIN_TOKEN` to
  a random token of 32–128 letters, digits, hyphens or underscores and
  restart bzminer; the page asks for it. Those requests have to reach
  bzminer over loopback, so use an HTTPS reverse proxy if you want to reach
  them from another machine.
- **From the shell**, the same actions are `bzminer --list-utilities`,
  `bzminer --utility <id>` (run once and exit) and
  `bzminer --startup-utility <id>` (run before the worker starts, once per
  supervisor). The equivalent configuration is
  `{"utilities":{"startup":["cmp100-unlock"]}}`.

  | ID | What it does |
  | --- | --- |
  | `bc250-unlock` | Live 24 → 40 CU operation on an AMD BC-250, with register readback. |
  | `bc250-restore` | Restore the factory CU mask. |
  | `cmp100-unlock` | Start the installed `cmp100-unlock.service` before mining. |
  | `cmp170-unlock` | Start the installed `bzminer-cmp170-unlock.service` before mining (compute unlock only). |
  | `cmp90-unlock` | Start the installed `bzminer-cmp90-unlock.service` before mining. |

- **Linux and root, for the startup actions.** They reload driver modules, so
  they need root, and they are unavailable inside the web worker: monitor
  handles can still hold the driver open after a Stop. Run one miner
  supervisor per host when a driver-reloading startup action is in play.
  The pages that only measure need neither.

### At your own risk

These tools change the machine: driver modules, firmware, registry state, a
GPU reset. They are here for operators who know their hardware. bzminer
gives you the measurements and the state, not a guarantee.

- The **GeForce tensor unlock** resets the card and hands it back to the
  driver. On a driver whose GSP does not accept that handover the card does
  not come back, and that cannot be undone from software - it needs a power
  cycle. The install therefore refuses on a driver newer than 610.43.03 and
  says what to do instead.
- The **CMP kernel unlock** replaces the distribution's driver modules with a
  patched build of NVIDIA's own source (downloaded by digest and patched
  with bzminer's patch). It moves the distribution's modules aside and puts
  them back when it is removed, and it backs up everything it replaces, but
  a write the card rejects can leave it unable to initialise until the rig
  is rebooted.
- **bzminer does not download vendor firmware.** The boot firmware the
  tensor unlock module runs, NVIDIA's 610.43.03 set, has to be on the
  machine already, in `/lib/firmware/gpu-unlock/610.43.03` or
  `/var/lib/bzminer/gpu-unlock/firmware/610.43.03`. The install refuses
  until the files the rig's cards need are there, and names the ones that
  are missing. The CMP unlock suite is an administrator-installed helper
  that bzminer drives and never replaces.
- **Qualify on the target machine.** The pages say which boards upstream has
  validated, and a card that is not on that list may not behave. Stress-test
  an unlocked board before you point a fleet at it.

Before an install or a removal starts, its page says what it will change
and whether a reboot has to follow.

## Hotkeys

The same on every screen. `h` prints this list *in the miner*, with the current
setting beside each key that has one, and `h` again closes it.

| key | |
|---|---|
| `h` | this list (again to close) |
| `c` | open the command line |
| `o` | next screen |
| `d` | device detail page |
| `u` | **pool details: url, wallet, worker, password** (again to close) |
| `p` | pause / resume mining |
| `q` | quit |
| `+` / `-` | more / less log detail, live |
| `i` / `I` | refresh faster / slower |
| `t` / `T` | CPU mining threads, up / down |
| `n` | aim the tuning keys at the next card |
| `g` / `G` | core clock offset, ±15 MHz |
| `l` / `L` | core clock lock, ±15 MHz |
| `m` / `M` | memory clock offset, ±50 MHz |
| `k` / `K` | memory clock lock, through the card's own steps |
| `w` / `W` | board power cap, ±5% of the card's range |
| `f` / `F` | fan, ±5% (takes the card off its fan curve) |
| `r` / `R` | fan curve aggressiveness, ±1 (the card stays on its curve) |

**`u` is the one to know when a pool is crediting you nothing.** It prints every
configured pool in failover order with its url, algorithm, wallet, worker name and
password, each on its own line — read from the *config*, not from the snapshot,
because the snapshot only carries the joined `wallet.worker` login, in which a
wallet typo and a worker typo look identical. The password is only shown for a
pool that actually set one, and it never leaves the console: the web host does not
answer that field, so nothing here reaches `/status`.

**The tuning keys move one card, not the rig.** `n` picks which, and its row is
marked `>` in the device tables and `▸` on the device page. A lock and an offset
are separate settings and a card can carry both, which is why each has its own key.
Every step starts from what the card is actually set to, read back per device, so
a rig started with an offset in `config.txt` does not jump on the first press.

### The command line

Press `c`, type, press enter. `Esc` cancels.

| command | what it does |
|---|---|
| `help` | list the commands |
| `pause` / `resume` | stop and restart mining without exiting |
| `oc ...` | overclock — [see below](#live-from-the-console) |
| `intensity <n>` | mining intensity on every device; `0` is auto |
| `level <name>` | log level: `network`, `debug`, `info`, `warn`, `error` |
| `output <name>` | switch screen by name |
| `quit` | exit |

## Overclocking

Three routes — a start script or `config.txt`, the console, or the web dashboard —
all going through **one implementation**, so they cannot disagree with each other.
Every refusal tells you *why* ("needs root/administrator", "the driver would not
expose the clock-offset API for this device") instead of failing quietly.

### What each device type can do

| device | power | core clock | memory clock | core voltage | fan |
|---|---|---|---|---|---|
| **NVIDIA** | yes | offset **and** lock | offset **and** lock | **lock**, held while mining, **and offset** | duty, temperature target, or automatic |
| **AMD** | yes | offset (and lock on Linux) | offset (and lock on Linux) | **offset** (RDNA2 and newer) | duty, temperature target, or automatic |
| **Intel Arc** (Windows) | yes | offset **and** lock | offset | **lock** (needs Intel's waiver) | — |
| **CPU** | — | — | — | — | — |

All three GPU vendors now take a core voltage setting — see
[Core voltage](#core-voltage) below. NVIDIA goes through NVML, plus NvAPI on Windows
and the driver's own interface on Linux. AMD goes through amdgpu's overdrive on Linux
and ADL Overdrive8 on Windows. Intel Arc goes through Intel's control library and is
Windows only. A knob a card cannot do is named, with the driver's reason, rather than
silently ignored. The fan curve below works on NVIDIA and AMD, because it is computed
by bzminer and handed to the driver as a duty; Intel cards report their fan but expose
no way to drive it. There is no CPU overclocking; use
[`--cpu_threads` / `--cpu_affinity`](#how-much-of-the-cpu-mines) to decide how
much of the processor mines instead.

On **Linux every knob is a privileged write** — run as root, or nothing applies.
On AMD, fan control additionally needs the amdgpu overdrive gate, which bzminer
turns on at startup when it is run as root. bzminer restores whatever it changed
when it exits.

On multi-GPU rigs, bzminer uses the detected device list to apply startup overclocks
and avoids rereading every card's clocks for each setting change.

### From the command line (or `config.txt`)

```
--oc-power-limit 160             board power cap, watts
--oc-core-clock-offset 150       core offset, MHz
--oc-memory-clock-offset 1000    memory offset, MHz
--oc-lock-core-clock 1600        pin the core clock; 0 unlocks
--oc-lock-memory-clock 810       pin the memory clock; 0 unlocks
--oc-lock-core-voltage 700       run the locked core clock at this voltage, mV (NVIDIA incl. Vmin unlock, Intel Arc)
--oc-core-voltage-offset -50     move the whole voltage curve, mV; negative = undervolt (AMD, NVIDIA)
--oc-xbar-ratio 0.6              crossbar (XBAR) clock ratio, 0.1..1.2; 0 resets (dual-rail NVIDIA)
--oc-xbar-min-voltage 675        XBAR / MSVDD minimum voltage floor, mV; 0 resets (dual-rail NVIDIA)
--oc-accept-intel-waiver         Intel Arc: accept Intel's waiver, required for any voltage change
--oc-fan-speed 60                fan duty, or a temperature target (below)
--oc-reset                       back to driver defaults
```

Each takes one value for every card, or **one per card**: `--oc-power-limit
160,180` sets 160 W on the first and 180 W on the second. A short list leaves the
remaining cards untouched.

`--oc-delay-ms 30000` holds the whole startup overclock back until the pool has
connected, plus that many milliseconds: a card clocked before it has a job can
crash on its first launch. With it, a rig that never reaches its pool is never
clocked. `0`, the default, applies the overclock at startup. The option takes
one value for the whole rig, not one per card.

On Windows and Linux with a supported NVIDIA card, `--oc-lock-memory-clock 405`
checks the actual memory clock under GPU load. If the driver drops the lock,
bzminer reapplies it and checks the clock again. Run as Administrator (Windows)
or root/`sudo` (Linux) for this setting. Passing `0` unlocks memory and stops
the checks. If the clock reaches 810 MHz under load and the log reports an NVIDIA
RM error, include the `metrics backend: nvidia` line from a run with
`--logfile-level debug` when reporting it. It identifies where driver access failed.

A worked example — mine xelis with the cards capped at 160 W, a mild core offset,
memory pushed harder, and the fans held at a temperature target:

```bash
./bzminer -a xelis -p stratum+ssl://us.vipor.net:5177 -w xel:YOUR_WALLET \
  --oc-power-limit 160 --oc-core-clock-offset 150 --oc-memory-clock-offset 1000 \
  --oc-fan-speed "t:60[25-75] tm:80[50-100]"
```

The same per card, in `config.txt`, where each entry is addressed by its
enumeration index:

```json
{
  "oc": { "power_limit": "160", "fan_speed": "t:60[25-75]" },
  "devices": [
    { "index": 0, "core_clock_offset": "150",  "memory_clock_offset": "1000" },
    { "index": 1, "core_clock_offset": "-100", "power_limit": "130" },
    { "index": 2, "lock_core_clock": "1600" }
  ]
}
```

A field left out of a `devices[]` entry falls back to the global `oc` block, so
the above caps all three cards at 160 W and gives each its own clocks — except
card 1, which asks for 130 W and gets it.

The underscore spellings from bzminer 1.x (`--oc_power_limit`, `--oc_fan_speed`,
`--oc_core_clock_offset`, …) are all accepted, so an old start script needs no
editing.

### Core voltage

Voltage is the setting that matters most for mining efficiency — a card's power
goes roughly with the square of it — and every GPU vendor takes one now.

**NVIDIA and Intel Arc: lock it.** `--oc-lock-core-voltage <mV>` runs the
*locked* core clock at that voltage, so it goes with `--oc-lock-core-clock`:

```
--oc-lock-core-clock 1500 --oc-lock-core-voltage 750
```

The console form is `oc clock=1500 voltage=750`, and in the web dashboard it is
*Tune* → *Lock voltage*. One value for every card or one per card, like the other knobs.

- **NVIDIA, on Windows and Linux (including below VBIOS Vmin).** bzminer unlocks
  the hardware NVVDD floor below VBIOS Vmin (e.g. below 800 mV on RTX 5070/5090,
  below 875–895 mV on Ada, below 762 mV on RTX 3080 Ti), pins the hardware rail
  floor and ceiling (+5 mV on Ada/Blackwell, +6.25 mV on Ampere), and applies a
  direct GPC voltage offset while keeping core offset at 0 MHz when possible
  (avoiding Blackwell clock-lock clipping). Everything — VFE equations, limits,
  and offsets — is restored cleanly to stock on exit or `--oc-reset`.
- **Stock comes back after a GPU fault, a crash or a kill too.** These voltage
  and crossbar settings stay on the card after bzminer stops, so before it first
  changes one it records the card's own value (until the next reboot or driver
  reload). After a GPU fault the worker puts the card back to stock before the
  watchdog restarts it. A worker or bzminer that is killed or crashes gets them
  back from that record when the next worker or run starts. When the worker keeps
  crashing and bzminer gives up, it first takes the overclock off the cards. Earlier
  versions could leave a card undervolted or capped until a reboot or driver reload.
- **The memory clock sets a floor.** On single-rail GDDR6/GDDR6X cards the core
  voltage cannot drop below what the memory clock domain requires (shown as
  `voltage.core.floor`, e.g. ~755–765 mV on RTX 4090 or 668.75 mV on RTX 3060 Ti
  at 405 MHz memory, and ~830 mV at full memory speed on an RTX 3070 Ti). bzminer
  re-reads the achievable hardware floor after unlocking and holds the lock there
  rather than capping below it. Lock memory down (`--oc-lock-memory-clock 405` or
  `810`) on compute-bound algorithms like Pearl to get the full undervolt.
- **Dual-rail XBAR ratio & minimum voltage (NVIDIA).** On dual-rail cards with a
  separate MSVDD/crossbar rail (RTX 3080/3080 Ti/3090, RTX 5070 Ti/5080/5090),
  `--oc-xbar-ratio 0.6 --oc-xbar-min-voltage 675` lowers crossbar speed and MSVDD
  voltage to save board power on tensor/compute-bound workloads like Pearl with
  no hashrate loss (and restores factory ratio/floor on exit, or after a fault
  or kill as above). Single-rail cards
  (RTX 5060 Ti, 5070, 4070 Ti SUPER, 4090, 3060 Ti) report both knobs unsupported.
- **Intel Arc, on Windows.** bzminer moves the card's voltage curve so the locked
  clock lands on your voltage, within −150..+60 mV of the card's own. Intel requires
  *you* to accept its overclock waiver first: `--oc-accept-intel-waiver`.
- A card with no core offset or RM voltage-limit support (e.g. CMP 170HX) refuses
  the lock and says so in the log and in place of the dashboard knob.

**AMD and NVIDIA: offset the whole curve.** `--oc-core-voltage-offset -50` needs
no clock lock — the card keeps boosting as usual, at less voltage for every clock.

- **AMD** (RDNA2 and newer): the voltage offset LACT and Adrenalin's slider set —
  every point of the card's curve moves down by that much. On Linux through amdgpu
  (kernel 6.7 or newer), on Windows through ADL. Measured on an RX 9070 XT: −50 mV
  gave 4.3% more Pearl at the same 316 W.
- **NVIDIA** (Windows and Linux): the driver has no voltage offset, so bzminer turns
  it into the core offset, which moves the curve up in MHz so each clock comes at a
  lower voltage. MHz per mV changes along a curve, so the offset is aimed at the top
  of the card's voltage range, where the curve is flattest, and then held back until
  no clock anywhere in the range is undervolted by more than you asked — lower
  voltages get less. It tells you the result: on an RTX 5060 Ti `-50` became "core
  +98 MHz (at most −50 mV anywhere from 635 to 1080 mV, typically −25)". Mining Pearl
  on an RTX 3070 Ti at 1815 MHz, `-50` took the core from ~990 to 963 mV. It replaces
  `--oc-core-clock-offset`, and goes down to −250. For an exact voltage, use the lock.

**Seeing it.** Every NVIDIA card's live core voltage is on its card in the web
dashboard (*Core Voltage*) and in the mining table (*Volt*). Under *Show all
metrics* (WebUI) and console `[a] all metrics` / `--gpu-info`, bzminer also shows
`voltage.core.floor`, `voltage.core.cap`, `voltage.core.vmin_limit`,
`voltage.core.offset`, `clock.xbar`, `clock.xbar.ratio`, `clock.sys`, `clock.hub`,
and on dual-rail cards `clock.xbar.target_ratio`, `voltage.msvdd`, `voltage.xbar.min`,
and `voltage.xbar.cap`, on Windows and Linux alike.

Too low a voltage does not slow a card down — it makes it compute wrong answers and
then hang. Step down 10–25 mV at a time, run each step for minutes, and watch the
rejected-share count.

**Let bzminer find the undervolt (NVIDIA).** `--oc-power-tuner` searches for the
most efficient voltage at a locked core clock by itself. It measures the starting
point, raises the core offset a step at a time until the card faults or slows,
lowers the lock while the rate stays within budget, and keeps the best TH/W point
one step clear of any fault:

```
--oc-lock-core-clock 1500 --oc-power-tuner --oc-power-tuner-loss 4.5
```

`--oc-power-tuner-loss` is the most rate it may give up, in percent (default 4.5).
Expect 15–30 minutes per card, best done one card at a time; a fault restarts the
worker and tuning carries on. The result is saved per card, algorithm and starting
overclock in `power-tuner.json` and reused on the next start, and
`--oc-power-tuner-reset` tunes again.

### Find a mining overclock with an OC sweep

Use `--oc-sweep` on **one GPU and one fixed algorithm**. Get the card's PCI
address from `./bzminer --gpu-info` and replace `23:0` below. This Pearl example
keeps memory locked at 810 MHz and gives each trial 60 seconds. It runs
locally without a pool or wallet.

For a quick priced example, set your electricity cost, pool fee and PSU
efficiency in `start_oc_sweep` in the release folder. Run `.\start_oc_sweep.bat 23:0` in an elevated Windows terminal
or `sudo ./start_oc_sweep.sh 23:0` on Linux. Pass your card's PCI address as
the only argument. The script uses Pearl on NVIDIA and looks up the coin's price
and network difficulty when it starts. The macOS copy is for reference.
For a sweep without prices, run the following command directly.

```bash
./bzminer -a pearl --devices 23:0 --oc-sweep --oc-lock-memory-clock 810 --oc-sweep-seconds 60
```

> [!WARNING]
> Trying overclocks can crash the GPU driver or freeze the PC. Save your work
> first. Every finished trial is saved, so a crash costs you one trial and
> [the sweep continues](#if-it-crashes) without the overclock that crashed.

bzminer prints about how long the sweep will take when it starts. After each
trial it prints the time left, the most it can still take and how many trials
remain. The estimate sharpens as trials finish.

**Settings you supply stay fixed**, including per-card and per-algorithm OCs
and the selected OC profile. Omit the memory lock to let bzminer test memory
clocks. An explicit `0` keeps memory unlocked. The sweep can vary power limits
where supported. On NVIDIA it can also test core locks, memory clocks the card
advertises and core offsets. To hold a particular voltage, supply a voltage
lock with a core lock. Voltages are only searched when you give a range (see
[below](#limit-what-the-sweep-tries)).

On AMD the sweep moves the card's **highest clocks**, which show up as core and
memory offsets in the results:

| AMD cards | What the sweep tries |
|---|---|
| RX 5000, 6000 and 7000 series, Radeon VII, Pro VII | Highest core clocks below what the card reaches under load, power limits and, except in a quick sweep, a highest memory clock up to 5% above stock. |
| RX 9000 series | Power limits. Core offsets and raised memory clocks only inside limits you set. A memory clock below stock can hang these cards, so bzminer never sets one. |
| RX 400 and 500 series, Vega 56 and 64 | Power limits. |

The sweep first puts an AMD card's clocks back to stock and keeps its power limit.
It depends on what the driver offers for your card, and Linux needs root. The
sweep says when it starts what it cannot search and why.

| Option | What it controls |
|---|---|
| `--oc-sweep-mode` | `quick` tests fewer settings, `normal` (default) refines around a promising result, `exhaustive` tries a wider grid. |
| `--oc-sweep-seconds` | Length of each trial **including warmup**, 10–3600 seconds, default 90. Finalists get separate confirmation trials of the same length. Give a card 60 seconds or more to settle after each change. If hashrate or power is still moving while bzminer measures, the sweep says so and suggests a length. |
| `--oc-sweep-max-temp` | GPU temperature limit in °C, 40–95, default 80. A trial that reaches it fails. The card cools down, hotter settings are left out and the sweep goes on. |
| `--oc-sweep-max-power` | Upper bound on power caps in watts, default `0` for automatic. Use `--oc-power-limit` to hold one cap throughout. |
| `--oc-sweep-target` | `auto` (default) selects `efficiency` without prices and `profit` with prices. You can also choose `hashrate` or `balanced` (lowest watts within 2% of the best daily profit). |
| `--oc-sweep-output` | Parent folder for the run, default `oc-sweeps`. |
| `--oc-sweep-new` | Start over instead of [continuing an unfinished sweep](#if-it-crashes). |
| `--oc-sweep-reboot` | [Carry on after the PC restarts](#leave-it-alone), and restart the PC when a trial costs it the card. |
| `--oc-sweep-retry-unstable` | Try overclocks again that crashed this card in an earlier sweep. They are left out otherwise. |

#### If it crashes

`sweep.json` in the run folder is written to disk before and after every trial.
If bzminer's worker crashes, it restarts and the same sweep goes on. If bzminer
stops or the PC has to be restarted, **start bzminer again**: run the same command,
or start mining as before if the dashboard started the sweep. bzminer finds the
sweep that was cut off, keeps its finished trials and carries on in a new run folder.
If the crashed OC is still on the card, bzminer puts the card back to stock first.

**What crashed is not tried again, and neither is anything past it.** A trial that
crashes the card, stops it hashing or makes it calculate wrongly is marked *unstable*.
The sweep then leaves out that overclock, higher offsets, deeper undervolts and faster
core clocks at the same offset. Later sweeps of the same card and algorithm leave them
out too, unless you add `--oc-sweep-retry-unstable`. A value the driver refuses rules
out the values past it in the same way.

Everything else that goes wrong costs one trial: a refused setting, a trial that gets
too hot, missing sensor readings. Crashes do not use up `--watchdog-restarts` as long as
trials finish between them. If bzminer gives up because it keeps crashing, it first puts
the cards it changed back to stock. The sweep ends early only after six failed trials in a row,
when bzminer cannot stay up long enough to finish one, or when the card takes no settings
at all, and you can continue it then.

When several cards sweep at once from the dashboard, a driver crash stops them all and does
not say whose overclock caused it. So nothing is marked unstable yet: when bzminer is back,
each card first runs again the trial the crash interrupted, one card at a time. A card whose
trial crashes again then knows it was its own. After that the cards sweep together again.

A sweep from the last 7 days is continued with the same GPU, algorithm, mode, trial
length, fixed OCs and limits. Prices may differ. Add `--oc-sweep-new` to start over.
The web dashboard lists unfinished sweeps with why they stopped, and offers:

- **Continue** goes on with the settings the sweep was started with.
- **Change settings** lets you set other limits, locks or trial lengths first. Finished
  trials that still fit are kept and the rest of the search uses the new settings.
- **Discard** stops offering it. Its files stay.

#### Leave it alone

A long sweep does not need you to watch it. Add `--oc-sweep-reboot`, or tick **Carry on
after a PC restart** in the dashboard:

- Until the sweep ends, bzminer starts by itself with the PC and carries on. On Linux that
  is a systemd service and needs root. On Windows it is a scheduled task, needs an
  administrator and starts once you have signed in. HiveOS, mmpOS and your own
  service start bzminer already, so nothing is added there.
- When a trial costs the PC its card and only a restart brings it back, bzminer restarts the
  PC, at most five times per sweep. Without this option it never does.

#### Several cards of the same model

Sweep them all at once from the dashboard, or sweep one of them. Its result then serves the
others, in the dashboard under **Winners**:

- **Apply to all** sends a winner to every card of that model mining the same algorithm.
- **Check on the other cards** measures just the winners on each of them, one card after
  the other. That takes minutes, and each card gets the OC that is best on it. Two cards
  of one model can differ in how far they go.

From the command line, `--oc-sweep-use identical` mines with each card's own newest sweep
and gives a card without one the newest sweep of the same model.

#### Limit what the sweep tries

`--oc-sweep-limit-<knob> <min>:<max>` keeps every trial inside a range. Either
end can be left out, for example `:1800` or `1200:`.

```bash
./bzminer -a pearl --devices 23:0 --oc-sweep --oc-lock-memory-clock 810 \
  --oc-sweep-limit-core-clock 1200:1800 --oc-sweep-limit-core-voltage 750:850
```

| Option | Unit | Effect |
|---|---|---|
| `--oc-sweep-limit-core-clock` | MHz | Core locks to try, in 15 MHz steps. The maximum is tried too, also when the card runs slower than that now. With a maximum the core never runs unlocked. |
| `--oc-sweep-limit-memory-clock` | MHz | Only the card's own memory clocks inside the range are tried. With a maximum below the fastest, memory never runs unlocked. |
| `--oc-sweep-limit-core-offset` | MHz | Core offsets to try. The maximum can go past the sweep's usual +45 to +120. A minimum above 0 keeps the core locked in every trial. |
| `--oc-sweep-limit-power` | W | Power limits to try. The maximum is the same setting as `--oc-sweep-max-power` and never raises the card's current limit. |
| `--oc-sweep-limit-core-voltage` | mV | Needs both ends. Each trial locks the core and holds a voltage in the range, higher for faster clocks, in place of core offsets. |
| `--oc-sweep-limit-voltage-offset` | mV | 0 or below, with a minimum such as `-100:`. Takes the place of core offsets. |
| `--oc-sweep-limit-memory-offset` | MHz | Memory offsets to try, with the memory clock unlocked unless you lock it. |
| `--oc-sweep-limit-xbar-ratio` | | Dual-rail NVIDIA cards. Needs a minimum, 0.1 or more. Without a maximum it goes down from the card's stock ratio. |
| `--oc-sweep-limit-xbar-min-voltage` | mV | Dual-rail NVIDIA cards. Needs a minimum. Without a maximum it goes down from the card's stock voltage. |

Core clock, memory clock, core offset and power are searched anyway, so a range
only sets how far they go. **The other knobs stay at stock until you give them a
range**, and are then searched inside it. To search XBAR, use
`--oc-sweep-limit-xbar-ratio 0.6: --oc-sweep-limit-xbar-min-voltage 675:`. The sweep
lowers both together on the best overclock it found. Use a range on only one of core offset,
core voltage and voltage offset: they move the same voltage curve. On NVIDIA,
memory clock ranges are for the RTX 30 series and newer.

On AMD the clock ranges are for the highest core and memory clock. A maximum above
stock lets the sweep try raised clocks, a minimum below stock lowered memory clocks.
The voltage offset is a separate control there and can be combined with a core clock
range. An RX 9000 card takes a core offset range instead of a core clock range.

If the card refuses one of the added
values, such as a voltage below what it can reach, that trial is skipped and the
sweep carries on. The report lists the limits. In `config.txt` they are
`"sweep": {"limits": {"core_clock": {"min": 1200, "max": 1800}}}`, with
`min_power` and `max_power` next to `limits`.

#### Price the sweep

For profit estimates, supply your electricity cost per kWh and name the coin. With an
electricity cost alone the sweep looks for the best efficiency.
bzminer looks up its price, network difficulty and block reward before the sweep
starts, and prints what it found.

```bash
./bzminer -a pearl --devices 23:0 --oc-sweep --oc-lock-memory-clock 810 \
  --oc-sweep-coin prl --electricity-cost 0.10 --pool-fee 1 --psu-efficiency 92
```

| Option | What it does |
|---|---|
| `--list-coins` | Lists the coins bzminer can look up and the algorithm each one uses, then exits. |
| `--oc-sweep-coin` | The coin, by symbol or name (`prl` or `pearl`). It must be mined with the algorithm you are sweeping. |
| `--oc-sweep-currency` | Currency for the price, default `USD`. Give `--electricity-cost` in the same one. |

A coin without a profile stops the launch with a message listing the available
ones. You can then supply the figures yourself. Add `--coin-price` or
`--coins-per-th` next to `--oc-sweep-coin` to replace just one looked-up value.
If the lookup fails, bzminer stops before it changes any clock.

For any other coin, supply **gross daily revenue per TH/s** in the same currency
as the electricity cost. This example uses hypothetical US dollar prices.

```bash
./bzminer -a pearl --devices 23:0 --oc-sweep --oc-lock-memory-clock 810 \
  --electricity-cost 0.10 --revenue-per-th 0.004 --pool-fee 1 --psu-efficiency 92
```

You can replace `--revenue-per-th` with `--coin-price` and `--coins-per-th`
(gross coins per TH/s per day). Use the same TH/s basis even if the algorithm
displays MH/s. bzminer deducts the algorithm's dev fee and your pool fee
(0% to below 100%, default 0%) once, then subtracts the cost of 24 hours of
board power adjusted for PSU efficiency (0.01–100%, default 100%).
Other rig power is excluded. For `profit` and `balanced`, if no confirmed
OC earns a positive amount, bzminer skips profile export and automatic application.

Open `oc-sweeps/run-<id>/summary.txt` for the recommendation. With prices,
it also lists the electricity rates at which each confirmed OC is the most
profitable and the rate at which switching off makes sense. `results.txt`
and `results.csv` list the trials with requested settings, measured clocks,
hashrate, watts, efficiency (TH/W for Pearl) and status. See `hashrate-power.png`
and `efficiency.png`, plus `profitability.png` and `electricity-cost.png` when
priced. Recalculate from `sweep.json` after a price change. This ranks only
confirmed settings, writes a new report folder and leaves the GPU alone.

```bash
./bzminer --oc-sweep-recalculate oc-sweeps/run-123/sweep.json --electricity-cost 0.08
./bzminer --oc-sweep-recalculate oc-sweeps/run-123/sweep.json --oc-sweep-coin prl   # today's price
```

To mine with the saved `sweep` profile, replace `run-123` with your actual run
folder and supply your wallet, pool and the same GPU.

```bash
./bzminer --config oc-sweeps/run-123/oc_profiles.json --oc-profile sweep \
  -a pearl --devices 23:0 -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET
```

For a live sweep, omit `--bench` and supply `-p` and your wallet directly on the command line.
Add `--oc-sweep-apply` to keep mining on that pool with the selected OC.
If the worker crashes after the winner was applied, it restarts and mines on with it.
Local sweeps stop after testing. Normal exit and Ctrl+C return changed controls
to driver defaults. A clock offset from another tool such as Afterburner is cleared
before the sweep starts, so reapply those settings yourself. Run
`--oc-power-tuner` separately. Check a winning OC on your pool over a longer
period before relying on it for continuous mining.

#### Follow the price without sweeping again

The best OC depends on what the coin earns, and its price, difficulty and block
reward keep changing. The trials stay valid, so bzminer can look those figures up
again, price the OCs the sweep confirmed and move the card when another one now
earns clearly more. It does this while it mines with a sweep's result:

```bash
# sweep on your pool, then keep mining and check prices every hour
./bzminer -a pearl --devices 23:0 -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET \
  --oc-sweep --oc-sweep-apply --oc-sweep-coin prl --electricity-cost 0.10

# later: mine with each card's newest finished sweep, no new sweep needed
./bzminer -a pearl -p stratum+tcp://us.pearl.herominers.com:1200 -w prl1YOUR_WALLET --oc-sweep-use latest
```

| Option | What it does |
|---|---|
| `--oc-sweep-price-check` | Minutes between checks, default 60. `0` turns them off. Otherwise 5 to 10080 (a week). |
| `--oc-sweep-use` | `latest` mines with the newest finished sweep of each card for its algorithm, from `oc-sweeps` (or your `--oc-sweep-output`). `identical` also covers cards of the same model [without a sweep of their own](#several-cards-of-the-same-model). You can also name one `sweep.json`. The saved prices and electricity cost are used unless you give new ones. The first check runs right away. |

Checks need a coin (`--oc-sweep-coin`, or **Fill from network** in the dashboard),
an electricity cost and the `profit` or `balanced` target. The best OC for
`efficiency` or `hashrate` does not depend on prices. A value you typed
yourself, such as `--coin-price`, is left alone. With checks on, the sweep also
confirms up to three more OCs that would win if earnings halved or doubled, which
adds a few trials.

bzminer only moves between OCs the sweep confirmed, and only for a gain larger
than measurement noise. If a lookup fails, the card stays on its OC and bzminer
tries again within 5 minutes. If no OC pays for its power, mining goes on with
the one that loses least and the log warns you. Changing the card's overclock by
hand ends its checks. Sweep again after a driver update or a miner release that
changes the algorithm's speed.

#### Look at past sweeps

In the web dashboard, **Saved sweeps** under **OC Sweep** lists every sweep in the
rig's `oc-sweeps` folder, from the command line or the dashboard. **View** opens one
with each overclock it tried, its hashrate, power, efficiency and profit, the charts
and the winners. **Apply now** sends a winner to the card until bzminer restarts.

#### Get the overclock as command-line options

To set a sweep's result yourself, in a start script or a mining OS, print it as options:

```bash
./bzminer --oc-sweep-list
```

It lists your saved overclocks and the winners of each card's newest finished sweep per
algorithm (`--oc-sweep-list-all` for every finished sweep), each with the options that set
it, for example `--oc-lock-core-clock 1455 --oc-lock-memory-clock 810 --oc-power-limit 420`.
Use them in place of your own `--oc-*` options: a sweep measures from stock. With several
cards, give one value per card in device order (`--oc-power-limit 300,280`), or use the
`devices` entry for `config.txt` it prints, which finds the card by its PCI address. It reads
`oc-sweeps` (or your `--oc-sweep-output`) and leaves the GPUs alone. In the dashboard,
**Copy command line** on a winner or a saved overclock copies the same options.

#### Use the result from now on

Press **Use from now on** on a winner, right after the sweep or under **Saved sweeps**.
bzminer sets that overclock on the card now, at every start, and whenever the card mines
that algorithm. With several cards of one model, **Use on all from now on** saves it for
each of them.

- It is kept in `saved-overclocks.json` in the folder bzminer runs in, one per card and
  algorithm. Your `config.txt` and start script stay as they are.
- It replaces the clocks, voltages and power limit your settings give that card. Your fan
  setting stays, unless the sweep held the fan at a fixed speed.
- When you change those settings later, your new settings are used and the log says so. Save
  the overclock again to go back to it.
- **Saved overclocks** on the same page lists them. **Forget** removes one. Start with
  `--oc-saved 0` to ignore them all.
- The card stays on that overclock. To have bzminer move it as prices change, use
  `--oc-sweep-use latest` instead. A saved overclock comes first when a card has both.

#### From the web dashboard

A running miner can sweep a card without a restart. Open the dashboard
(`http://<rig>:4014/`) and choose **OC Sweep**:

1. Under **Algorithm and prices**, choose the **Algorithm** first. The prices below it
   fill themselves in: the electricity cost you started bzminer with
   (`--electricity-cost`), and the network difficulty, block reward and price of the
   coin you mine. If something is missing, the page asks for it above **Start sweep**.
   When your algorithm mines several coins and bzminer cannot tell which, choose the
   **Coin**. **Fill from network** looks the figures up again. You can edit every
   value, or give your own revenue or coins per day instead, and bzminer leaves what
   you typed alone. You can also fill them in or change them
   when the sweep is done: the profits, the selected OC and the winners then follow.
   If an OC that wins at the new prices was measured only once, **Measure it again**
   gives it a second trial and saves the sweep at these prices.
2. Under **GPUs and search**, tick every card that mines that algorithm you want to
   sweep. They sweep at the same time, each on its own. A card the sweep cannot use says
   why, for example profit switching or the power tuner owns its clocks. You can tick
   another card while others sweep and start it too.
3. Choose the search (`quick`, `normal` or `exhaustive`), the target, the
   seconds per trial, the temperature limit and an optional power ceiling.
4. Under **Overclock**, tick any knob to hold it fixed. Locks and limits are per card:
   click a card's name to set its own. It starts with the
   card's current value. Unticked core and memory locks, the core offset and
   the power limit are searched. Other unticked knobs stay at stock. Choose
   **Set limits** to open a minimum and maximum for each knob. They work like
   the [command-line limits](#limit-what-the-sweep-tries), so a voltage, memory
   offset or XBAR range adds that knob to the search. On cards with XBAR controls,
   tick **Search XBAR too** to add both, down to 0.6 and 675 mV. On other cards the
   XBAR settings are greyed out.
5. The **Plan** shows the first trials and an estimated duration. Choose
   **Start sweep**, or **Start 3 sweeps** with three cards ticked.

Each card is reset to stock and swept while it keeps mining on the same pool.
With several sweeps running, **Progress** lists them all with their trials and time left.
Click one to watch it, or **Stop** it alone. For the card you watch, the page shows the
stage, trial count, time left and each trial's warmup and
measurement. Charts show hashrate and power over time, hashrate against power
and daily profit per trial. When the sweep ends, the card keeps the selected
OC if you ticked **Keep mining with the selected OC**. Set the minutes between
[price checks](#follow-the-price-without-sweeping-again) below that box. The
**Price checks** panel then shows each card's current OC, its profit and the next
check. Otherwise the card returns to its configured overclock.
**Use from now on** [keeps a winner](#use-the-result-from-now-on) for every later start.
**Apply now** only tries it until bzminer restarts. Stopping the sweep also returns the card. Pausing mining or a lost pool
connection only makes the sweep wait. Unstable trials are red in the table, with the
reason and a button that sets a limit below them. The same
results, report and `oc_profiles.json` go to `oc-sweeps/run-<id>/`. A
`--oc-sweep` run is shown on the same page.

**Fill from network** and `--oc-sweep-coin` use WhatToMine for the coin and
Coinbase for the exchange rate, or the BitcoBoost explorer and NonKYC for BCBO.
The miner contacts them when you open the **OC Sweep** page with no figures of your own
in it, press the button or name a coin, and again at each price check.
`--earnings-interval 0` stops the page from looking them up by itself. Difficulty and block reward are 24-hour
averages where the site publishes them. The price is in the currency you typed
(`$`, `€`, `£` or a code such as `CAD`). Warthog pays for the GPU and CPU rates
combined, so its earnings cannot be worked out for one card.

The web UI has no authentication. Anyone who can reach its port can start a
sweep, as with the **Tune** panel.

### Fan control

Takes a fixed duty, or a temperature target with a range to move inside:

```
--oc-fan-speed 60                            just run at 60%
--oc-fan-speed "t:60[25-75]"                 hold the CORE at 60C, using 25-75% fan
--oc-fan-speed "th:70[30-90]"                the same, aimed at the HOTSPOT
--oc-fan-speed "tm:80[50-100]"               the same, aimed at MEMORY temperature
--oc-fan-speed "t:60[25-75] tm:80[50-100]"   both — whichever wants more fan wins
```

That last form is the one worth knowing: a card can sit at a perfectly comfortable
core temperature while its memory cooks, and the second clause is what catches it.
The fan moves gradually toward the target rather than jumping, and stays inside
the range you gave.

**How hard it chases the target** is the aggressiveness, 1 to 10. The default, 5,
moves the fan 1% per degree off target, at most 2% a second. Each step up moves
it about 30% faster, so 10 is four times as fast and 1 about a third as fast.
Higher holds the temperature tighter and the fan is busier; lower is quieter and
lets the temperature drift further before catching it.

```
--oc-fan-aggressiveness 8              every curve, unless it says otherwise
--oc-fan-speed "t:60[25-75] a:8"       this curve's own, with a:
```

In `config.txt` it is `"fan_aggressiveness": 8` under `oc` (or under an
`oc_algos` entry, for one algorithm), or `a:8` inside any `fan_speed` — a card's
own `devices[].fan_speed` included, which is how two cards get different ones.
While it mines, `r` / `R` moves the selected card's aggressiveness up or down
by one; the card stays on its curve, and `oc <dev> fan=default` goes back to
the startup setting.

A fixed duty set live — from the console, the `f`/`F` keys or the dashboard —
takes the card off its curve and holds that duty; it no longer creeps back to the
curve a few seconds later. `oc <dev> fan=default` puts the startup curve back, and
so does an algorithm switch or a restart.

A card keeps a fan duty or a locked clock until something clears it, so a run that
is **killed** rather than closed leaves them behind. `bzminer --oc-reset` on its
own undoes them.

In monitoring mode (`--dmon`), where no card is mining, the overclock, the fan
curve and `--oc-reset` go to every card **your device selection keeps in**.
`--devices` / `device_select`, `--nvidia 0` / `--amd 0` / `--intel 0` and
`devices[].enabled: false` leave a card alone there exactly as they keep it from
mining, and the log names each card it left alone. So `bzminer --dmon --oc-reset
--intel 0` puts the NVIDIA and AMD cards back to stock and does not touch an Arc.
With no selection, every card is reset. In this mode name cards by **pci id**
(`--devices 23:0,2a:0`) or type (`--devices nvidia`), not by number: monitoring
does not number cards the way mining does, so a number selects nothing there, and
`--devices !2` leaves every card alone rather than guess which one you meant.

### Live, from the console

Press `c`, then:

```
oc                                  what is there, and what each card is set to
oc 150 500                          +150 core, +500 memory on every card
oc 0 core=+150 mem=+500             card 0 only
oc all fan=70                       every card
oc 1 power=300 clock=2600           card 1: 300 W limit, 2600 MHz locked core
oc 2 mem=1200 fan=85                card 2: +1200 memory, fans at 85%
oc 3 memclock=810                   card 3: memory locked to 810 MHz
oc 0 clock=1305 voltage=700 memclock=405   card 0: 1305 MHz at 700 mV, 405 MHz mem
oc 0 xbar=0.6 xbarmv=675            card 0 (dual-rail NVIDIA): XBAR ratio 0.6, min 675 mV
oc 0 fan=auto                       hand the fan back to the driver
oc 0 fan=t:60[25-75] tm:85[50-100] a:7   card 0: a fan curve, live
oc all fan=default                  every card back to its startup fan setting
oc reset [dev|all]                  undo it
```

The settings are `core`, `mem`, `power`, `clock`, `memclock`, `voltage`, `vo`,
`xbar`, `xbarmv` and `fan`. `core` and `mem` are **offsets** in MHz; `power` is
watts; `clock` and `memclock` lock the core and the memory to an absolute MHz,
and `0` unlocks; `voltage` locks core voltage in mV (with `clock=`); `vo` is
voltage offset in mV; `xbar` and `xbarmv` set the XBAR ratio (`0.1..1.2`) and
XBAR/MSVDD minimum voltage (mV) on dual-rail NVIDIA GPUs; `fan` is a duty
percentage, `auto`, a curve in the `--oc-fan-speed` form (commas work in place of
the spaces), or `default` for the curve the card was started with. A duty stops
the curve; `oc` on its own shows which cards are on one. A device is named by its number, by its PCI address as the
tables print it (`oc 29:0 fan=70`), or by `all`.

A memory lock is only honoured at one of the clocks the board publishes as
lockable — ask for anything else and the driver quietly runs the nearest one it
does support, so bzminer reads the clock back and tells you what the card is
actually doing. The [device page](#device--the-hardware-inspector) lists a card's
lockable clocks, and so does `--gpu-info`.

`fan=auto` is not `fan=0`. Zero means *stop the fan*.

### With the hotkeys

For nudging by feel while watching what a number does. They move **one card** —
the one `n` (or the device page's `←`/`→`) is aimed at, marked `>` in the tables:

| key | step |
|---|---|
| `g` / `G` | core clock **offset**, ±15 MHz |
| `l` / `L` | core clock **lock**, ±15 MHz |
| `m` / `M` | memory clock **offset**, ±50 MHz |
| `k` / `K` | memory clock **lock**, to the card's next / previous supported state |
| `w` / `W` | board power cap, ±5% of the card's range |
| `f` / `F` | fan duty, ±5% — takes the card off its fan curve until `oc <dev> fan=default` |
| `r` / `R` | fan curve aggressiveness, ±1 (1 gentle … 10 aggressive) — the card stays on its curve |

An offset and a lock are separate settings on the same domain, which is why each
gets its own key: a locked card can still carry an offset, and `l`/`L` is the only
way to *set* a lock from the keyboard. Each press starts from what the card is
actually running, read back per device, and the result line says which knob moved
and where it landed.

**Live changes last for this run only.** Whatever you change from the console,
the hotkeys or the dashboard, every card goes back to the overclock bzminer was
started with when the watchdog restarts the miner (after a hang or a GPU fault) or
the miner switches algorithm: the command line, `config.txt`, or that algorithm's
`--oc-algo` settings. To keep a setting, put it there.

### What to reach for, per algorithm

Starting points, not measured claims — every card is different, and the honest
test is [`--benchmark`](#benchmarking-and-mining-without-a-pool), comparing the
pool-hashrate column it derives from accepted shares.

| algorithm | bound by | what usually pays |
|---|---|---|
| `ergo` | memory bandwidth | memory offset first, then trim the power limit — the core has slack |
| `ethash`, `etchash` | memory bandwidth, almost entirely | memory offset first, then take the power limit down hard — every hash is 8 KB of DAG reads, so the core spends most of its time waiting and the clock buys very little |
| `kawpow` | memory, with a real core component | memory offset, and a core **lock** rather than a big offset: KawPow's power draw is spiky and boost wanders |
| `xelis` | memory | memory offset, power limit down; the core buys little |
| `quantus` | integer compute | tune core clock and voltage, and lock memory low on GeForce. The CMP 170HX 40 GB automatically uses one CUDA stream with 16M batches. |
| `pearl` | compute (Tensor / INT) | lock memory down (`405` or `810` MHz), lock core clock + core voltage (`--oc-lock-core-clock` + `--oc-lock-core-voltage`), and on dual-rail NVIDIA cards lower XBAR (`--oc-xbar-ratio 0.6 --oc-xbar-min-voltage 675`) |
| `warthog` | both halves at once | leave the GPU near stock and give the CPU room — the verus stage is what the tuner balances against, and a card pushed until it throttles drags the whole pair down |
| `randomx`, `zecnero`, `verus` on the CPU | CPU cache and memory | nothing here applies; see [`--cpu_threads`](#how-much-of-the-cpu-mines) |

On a Linux 40 GB CMP 170HX, requesting a 1410 MHz core with a 180 W power limit delivered 411.78 MH/s of verified Quantus work at 178.88 W. The card averaged 1393 MHz core under the cap and held 1215 MHz HBM. For lower power, a 990 MHz core lock with the factory 250 W limit delivered 296.23 MH/s at 79.96 W. The card held 990/1215 MHz throughout all six comparison windows.

On the same rig, the RTX 3070 Ti held 1350/405 MHz with a 675 mV core-voltage request and the RTX 3060 held 1320/405 MHz at a requested 650 mV. Their loaded voltages measured 681 and 656 mV. Together with the 990 MHz CMP, these settings delivered 751.46 MH/s of pool-verified work at 188.99 W of total GPU board power.

For higher hashrate on that rig, the RTX 3070 Ti, CMP 170HX and RTX 3060 requested 1890/1410/2025 MHz core with power limits of 200/180/150 W. Both GeForces used 405 MHz memory. Their offsets reached +210 and +195 MHz respectively, in stages under load. Across four runs the sealed Linux build from `b277945a1` delivered 1,094.99 MH/s at 490.43 W.

The Intel Battlemage Quantus kernel includes a fix for intermittently missed shares. The G21 kernel also uses shorter field arithmetic. A Windows Arc B570 averaged 81.94 MH/s of verified work at 100.76 W with a +300 MHz core offset.

Quantus now prepares part of each new pool job on the CPU for Arc B570 and B580, GeForce RTX 30-series Ampere (SM86), and RTX 40-series Ada cards. The miner selects this path automatically. Its effect on accepted hashrate depends on how often the pool sends a new job. The bundled Battlemage and CUDA zero-sum kernels also retain valid share candidates that the previous target check could discard.

On the desktop GeForce RTX 5060 Ti, RTX 5070 and RTX 5070 Ti, Quantus automatically uses a CUDA kernel with shorter carry chains in the twelve-element field sum. A separate local-pool comparison on doc-rig1’s RTX 5060 Ti explicitly selected each kernel and set 128-thread blocks and 32M nonces per batch at 2,872 MHz core and 810 MHz memory. The updated kernel delivered 342.7 MH/s at 136.1 W against the previous kernel’s 307.4 MH/s at 131.5 W. Both rates are based on verified shares.

On an RTX 3060 Ti using one mining instance and one CUDA stream, Quantus reads the first 32 candidate nonces along with the result count. The host can verify small result sets as soon as that transfer completes. To test this mode on the card by itself, use `--set quantus.double_buffer=false`. This setting applies to the whole miner process.

When you use `--duplicate-devices` with Quantus, each mining instance advances its own nonce range. This fixes duplicate shares that could occur when a CUDA launch searched more nonces than the host had reserved. On the tested Windows rig with an Arc B570, use one instance per GPU. The Intel display driver reset with additional instances active, including when only the GeForce cards had copies.

Two rules that hold everywhere: **cap power before you raise clocks** — an
efficiency gain is usually a watt saved, not a megahertz added — and **change one
thing at a time**, because `poolhr` takes hours to mean anything and two changes
at once cannot be told apart.

## Safety limits

Off by default. Turn on what you want and bzminer will park a card that misbehaves
and bring it back when it recovers — **only the offending card stops, the rest of
the rig keeps mining**.

```bash
--set safety.max_temp_c=85      # pause a GPU over 85 C
--set safety.max_power_w=600    # ...or over 600 W board power
--set safety.sustain_s=15       # only after 15s over the limit, not on a spike
--set safety.resume_margin=5    # resume once it is 5 back under
--set safety.resume_s=10        # ...and has stayed there 10s
```

Set the temperature limit first. It works on every card, and hardware in trouble —
a failing 12VHPWR connector included — gets hot. It is checked against the hotter
of the core and hotspot temperatures.

The same keys work in `config.txt` (`"safety": { "max_temp_c": 85 }`); a value given
on the command line wins over the file. The startup log says what is in force
(`safety: auto-pause a GPU that sustains temp>85C for 15s`). A paused card logs
`SAFETY: paused ...`, its row reads `Safety-paused: temp 86.0C > 85.0C` with no
hashrate, and `SAFETY: resumed` follows once it has cooled.

There are 12VHPWR current limits too (`safety.max_current_a`, and per-pin
`safety.max_pin_current_a` / `safety.max_pin_imbalance_a`), but they need sensors
only some boards carry. `config.txt` says exactly which.

## Benchmarking and mining without a pool

Two ways to make the miner work without pointing it at anyone, answering two
different questions. Neither needs a wallet, an internet connection or an account.

**`--bench`** — mine a job made up locally. No sockets at all. This answers *"does
this machine mine this algorithm"*: it exercises the kernels and the CPU path and
nothing else.

```bash
./bzminer --bench -a ergo         # also: xelis, pearl, warthog, verus, randomx, zecnero, kawpow, sha256d
```

**`--benchmark [difficulty]`** — the measurement tool. bzminer starts a **real
stratum server inside itself**, on a local port, then connects to it over TCP like
any other pool. The whole client path runs: subscribe, authorize, `mining.notify`,
share submit, the server's answer, the a/r/s counters and the pool-hashrate column.
With no difficulty, each algorithm serves the target its `--bench` job uses, so a
plain `--benchmark` does the same work on the devices as `--bench`, with the pool
path on top. The local server accepts every share without checking it (C29's is the
exception), so it tests the path rather than the shares — the miner checks its own
shares before it submits them.

```bash
./bzminer --benchmark -a warthog              # the --bench target
./bzminer --benchmark 25000000000000 -a pearl # fixed difficulty 25T
```

The difficulty is in the algorithm's own pool units — what a pool's difficulty
means to that algorithm: about 2^32 hashes for ethash, kawpow and nexa, 2^16 for
verus, one hash for xelis, ergo, CFX and Pearl. Each plugin's README says which.
sha256d, cn, randomx, zecnero, quantus and bramring have no benchmark server: they mine
their `--bench` job and ignore the difficulty and the job interval, and the start
line says so.

**If you give a difficulty, pick it deliberately.** Too low and a fast rig floods
the local server with submissions and measures the plumbing instead of the kernel;
too high and you will wait a long time for enough shares to mean anything. As a
rule aim for a share every few seconds: Pearl on a big GPU wants `25000000000000`
(25T). One the algorithm's client cannot use is replaced, and the log says so.

**Compare accepted work over the same interval.** A low share count makes
`poolhr` noisy. If a gap persists after many shares, check for rejected or
stale shares, connection changes and time spent without a job.

Each benchmark job is held for ten minutes by default so that a memory-hard kernel
is not thrown away mid-batch every time the job refreshes, which would make
fixed-difficulty share accounting read low. `--benchmark-job-interval <ms>` changes
that; set it to something short, say `4000`, if what you actually want to exercise
is how the miner copes with jobs going stale.

Both modes honour everything else: `--nvidia` to test one vendor, `--oc-*` to
measure at a given power limit, `-o log` for a scrolling log instead of the
dashboard. Some algorithms register a benchmark screen of their own (xelis does),
and `--benchmark` opens it by default; `-o tui` overrides that.

For measuring a *narrower* CPU path than the hardware has — to find out what an
instruction set is actually worth on this rig — there are
`--disable_sse`, `--disable_avx2`, `--disable_avx512`, `--disable_vaes`,
`--disable_amx` and `--disable_huge_pages`.

## Mining through a SOCKS5 proxy

One flag, and it covers **every outbound connection** bzminer makes: your pools,
the dev-fee pools, and plugin downloads alike.

```bash
./bzminer -a xelis -p stratum+ssl://us.vipor.net:5177 -w xel:YOUR_WALLET \
  --proxy socks5://127.0.0.1:1080
```

With authentication (RFC 1929 user/pass):

```bash
--proxy socks5://user:password@proxy.example.net:1080
```

In `config.txt` it is `network.proxy`:

```json
{ "network": { "proxy": "socks5://user:password@proxy.example.net:1080" } }
```

The proxy is applied **before** the optional TLS wrap, so it covers plaintext
`stratum+tcp://` and `stratum+ssl://` identically, and the *proxy* resolves the
pool hostname — no DNS lookup for the pool leaves this machine. Empty (the
default) is a direct connection.

It does not touch the web dashboard, which is a listening socket rather than an
outbound one; use `http_address` for that.

## Pools, backups and failover

List as many pools as you like. The **first is primary and the rest are backups**:
bzminer connects to the primary, and on a disconnect rotates through the others
until one answers, then keeps mining there.

**It comes home on its own.** A failed primary is re-probed every five minutes on
a second, independent connection that does the real subscribe and authorize — so a
pool whose TCP is up but whose stratum is broken is never switched to — and when
it verifies, that already-live connection is promoted in place. No reconnect, no
gap, and the backup keeps mining right up to the switch.

```bash
./bzminer -a xelis \
  -p stratum+ssl://main-pool:5177   -w xel:YOUR_WALLET --worker rig1 \
  -p stratum+ssl://backup-pool:5177 -w xel:YOUR_WALLET --worker rig1
```

Each `-p` (or `--url`) starts a new pool, and the flags after it belong to that
pool. Anything you put *before* the first one applies to all of them, so a single
`-a xelis` covers the whole list.

The same thing in `config.txt`:

```json
{
  "pools": [
    { "url": "stratum+ssl://main-pool:5177",   "wallet": "xel:YOUR_WALLET", "worker": "rig1", "algo": "xelis" },
    { "url": "stratum+ssl://backup-pool:5177", "wallet": "xel:YOUR_WALLET", "worker": "rig1", "algo": "xelis" }
  ]
}
```

Backups must be the **same algorithm** as the primary; one that is not is skipped
with a warning saying so. `"pool": 0` picks one entry out of the list, `"pool":
[0, 2]` runs a chosen subset, `"pool": []` is monitoring mode, and omitting it
gives you all of them.

Other pool options: `stratum+ssl://` for TLS (add `--ssl-verify` to check the
certificate chain and hostname), `--pass <password>` where a pool wants one — note
`-p` is the pool URL, not the password — and `--proxy` for
[SOCKS5](#mining-through-a-socks5-proxy).

Press **`u`** in the console at any time to see every configured pool with its
wallet, worker and password, in failover order.

## Profit switching

`-a mo` (or `moneroocean`) is one pool connection. The login advertises the
algorithms this rig can mine and a hashrate for each; every job the pool sends
names the algorithm it currently considers most profitable, and bzminer follows.
That is the same login [MoneroOcean's profit switcher](https://github.com/MoneroOcean/multi-miner)
and their XMRig build use. It is not a local price calculator, and it is not
the Pearl+C29 dual route below, which mines two algorithms at the same time.

The MoneroOcean bridge drops late shares from the previous algorithm after a
switch and from earlier CN/GPU or C29 heights it has seen. A locally discarded
share is reported as stale. Jobs refreshed at the same height can still submit.

The default set is kawpow, ergo, etchash, cn/gpu, pearl and c29. randomx is
left out (its dataset is large, and the pool may then park the GPUs); add it
with `--mo-algos` if you want it offered. The first run measures each algorithm
that has no cached rate (`mo-perf.json`, keyed by PCI id) and then logs in.
Later runs reuse the cache when the requested OC settings still match.
Changing a selected OC profile remeasures the affected card/algorithm.
c29 tunes itself on a card's first run, and its rate is measured once that
has finished, so that first measurement takes a few minutes longer. c29
rates cached by v100.92 or earlier were taken during tuning and read far too
low, so c29 is measured once more after updating.
`--mo-benchmark-seconds 0` skips measuring and offers only matching cached rates.

```sh
./bzminer -a mo -p stratum+tcp://gulf.moneroocean.stream:10128 -w 4YOUR_MONERO_WALLET --pass rig1-gpu --devices1 gpu --mo-algos1 pearl,cn/gpu,c29
```

This GPU-only example offers Pearl, CryptoNight-GPU and C29. For CPU-only mining
through the same switching protocol, give the CPU its own list:

```sh
./bzminer -a mo -p stratum+tcp://gulf.moneroocean.stream:10128 -w 4YOUR_MONERO_WALLET --pass rig1-cpu --devices1 cpu --mo-algos1 randomx
```

With only `randomx` offered, the CPU stays on RandomX. To mine both at once,
use separate connections so a GPU algorithm choice cannot park the CPU:

```sh
./bzminer -a mo,mo --p1 stratum+tcp://gulf.moneroocean.stream:10128 --w1 4YOUR_MONERO_WALLET --pass1 rig1-gpu --devices1 gpu --mo-algos1 pearl,cn/gpu,c29 --p2 stratum+tcp://gulf.moneroocean.stream:10128 --w2 4YOUR_MONERO_WALLET --pass2 rig1-cpu --devices2 cpu --mo-algos2 randomx
```

### Different algorithm lists for different GPUs

Use one `mo` connection per GPU or group of GPUs that should switch independently.
For example, GPU 0 can offer `pearl,cn/gpu,c29`, GPU 1 can offer only
`pearl,cn/gpu`, and the CPU can offer only `randomx`. The pool chooses separately
for each connection. Only include algorithms supported by the selected cards,
their available memory and the installed plugins; the list does not add hardware
support. In particular, put C29 only on a GPU with enough available VRAM for it.
Replace the example PCI IDs below with those shown in your miner's device table.

Save this complete example as `config.txt`, then run `bzminer --config config.txt`.
The OC numbers illustrate per-card profiles for NVIDIA GPUs; replace them with
settings supported and tested on your cards.

```json
{
  "pools": [
    {"algo":"mo","url":"stratum+tcp://gulf.moneroocean.stream:10128","wallet":"4YOUR_MONERO_WALLET_HERE","worker":"","pass":"rig1-gpu0","devices":"0000:23:00","mo_algos":"pearl,cn/gpu,c29"},
    {"algo":"mo","url":"stratum+tcp://gulf.moneroocean.stream:10128","wallet":"4YOUR_MONERO_WALLET_HERE","worker":"","pass":"rig1-gpu1","devices":"0000:25:00","mo_algos":"pearl,cn/gpu"},
    {"algo":"mo","url":"stratum+tcp://gulf.moneroocean.stream:10128","wallet":"4YOUR_MONERO_WALLET_HERE","worker":"","pass":"rig1-cpu","devices":"cpu","mo_algos":"randomx"}
  ],
  "oc_profiles": {
    "gpu0": {
      "oc": {"power_limit":"150"},
      "oc_algos": {
        "pearl":  {"lock_core_clock":"1200","lock_memory_clock":"810"},
        "cn/gpu": {"lock_core_clock":"1050"},
        "c29":    {"lock_core_clock":"1200"}
      }
    },
    "gpu1": {
      "oc": {"power_limit":"140"},
      "oc_algos": {
        "pearl":  {"lock_core_clock":"1350","lock_memory_clock":"810"},
        "cn/gpu": {"lock_core_clock":"1100"}
      }
    }
  },
  "devices": [
    {"pci":"0000:23:00","oc_profile":"gpu0"},
    {"pci":"0000:25:00","oc_profile":"gpu1"}
  ]
}
```

For the equivalent CLI, save just the `oc_profiles` object in a separate file
named `independent-oc-profiles.txt`, wrapped in an outer JSON object:
`{"oc_profiles": {"gpu0": {...}, "gpu1": {...}}}`. Copy the complete profile
definitions above in place of the ellipses, then run:

```sh
./bzminer --config independent-oc-profiles.txt -a mo,mo,mo --p1 stratum+tcp://gulf.moneroocean.stream:10128 --w1 4YOUR_MONERO_WALLET_HERE --pass1 rig1-gpu0 --devices1 0000:23:00 --mo-algos1 pearl,cn/gpu,c29 --p2 stratum+tcp://gulf.moneroocean.stream:10128 --w2 4YOUR_MONERO_WALLET_HERE --pass2 rig1-gpu1 --devices2 0000:25:00 --mo-algos2 pearl,cn/gpu --p3 stratum+tcp://gulf.moneroocean.stream:10128 --w3 4YOUR_MONERO_WALLET_HERE --pass3 rig1-cpu --devices3 cpu --mo-algos3 randomx --oc-profile 0000:23:00=gpu0 --oc-profile 0000:25:00=gpu1
```

Commands are single lines so they can also be pasted into Windows PowerShell
or Command Prompt: use `bzminer.exe` there, and `./bzminer` on Linux/macOS.
For one GPU, remove pool 2 and its `devices` entry; for GPU-only
mining, remove the CPU pool. For CPU-only config, keep just the CPU pool and
omit `oc_profiles` and `devices`.

### OC profiles and algorithm changes

Clocks follow the algorithm. `oc` is the base, and `oc_algos.<algo>` replaces
any field you set, applied when that algorithm starts (and during its
benchmark, so the cached rate matches the clocks the pool will see):

```json
"oc": { "power_limit": "200" },
"oc_algos": { "kawpow": { "power_limit": "280" }, "etchash": { "power_limit": "250" } }
```

`--mo-min-time 120` is sent as `algo-min-time` (seconds the pool should wait
before switching again). TLS is `stratum+ssl://gulf.moneroocean.stream:20128`.
A normal algorithm can mine beside `-a mo` on separate devices. For example,
`-a mo,pearl,randomx --devices1 0000:23:00 --devices2 0000:25:00 --devices3 cpu`
keeps the second GPU on Pearl and the CPU on RandomX while the first GPU
switches. Each algorithm needs its own pool and wallet. A second `mo` pool
is another independent switching connection. Connections must use separate
devices when either one switches; overlapping assignments are rejected.
`--benchmark` and `--bench` do not combine with profit switching.

The pool assigns one algorithm per connection. To let the CPU and GPUs switch
independently, use two `mo` pools: same wallet, different worker passwords, each with
its own `devices` and `mo_algos`. The release examples `start_moneroocean.bat`
and `start_moneroocean.sh` are that one command. Cards on a connection are
summed, and the pool's choice applies to all of them. A card that should
switch on its own is another `mo` pool limited with `devices`.

Clocks are per algorithm, in `oc_algos`, and a switch applies them only to
the cards on that connection. The command-line form is `--oc-algo`:

```
--oc-algo pearl power=600 clock=2400 core=+400 mem=810
--oc-algo cn/gpu power=600 clock=2400 mem=13801
--oc-algo c29 power=600 clock=2400 mem=13801
```

`power`, `clock`, `core` and `mem` are `power_limit`, `lock_core_clock`,
`core_clock_offset` and `lock_memory_clock`. The long names work too. `cn`
in an algorithm list is `cn/gpu`, and that is the `oc_algos` key.

Named OC presets work with both fixed mining and profit switching. Define
them once in `oc_profiles`, then select a default with `--oc-profile eco` or
choose per card with `--oc-profile 0000:23:00=eco`. The config equivalent is
top-level `oc_profile` or `devices[].oc_profile`:

```json
{
  "oc_profiles": {
    "eco": {
      "oc": {"power_limit":"150"},
      "oc_algos": {
        "pearl": {"lock_core_clock":"1200", "lock_memory_clock":"810"},
        "cn/gpu": {"lock_core_clock":"1050"}
      }
    },
    "steady": {"oc":{"power_limit":"140", "lock_core_clock":"1350"}}
  },
  "devices": [
    {"pci":"0000:23:00", "oc_profile":"eco"},
    {"pci":"0000:25:00", "oc_profile":"steady"}
  ]
}
```

These clock examples target the tested NVIDIA cards; choose settings supported
by your own hardware. Use letters, digits and underscores in preset names.
A profile's `oc_algos` overlays its base `oc`. Selected
profiles overlay global `oc`/`oc_algos`; a card-specific profile overlays the
default profile, and explicit per-card OC fields have highest priority.
The algorithm settings also apply without `-a mo`. To define a preset entirely
on the command line, use `--set oc_profiles.eco.oc.power_limit=150` and
`--set oc_profiles.eco.oc_algos.pearl.lock_memory_clock=810` before selecting it.
An unknown selected name is an error. A switch resets only its own cards before
applying the new settings; CPU connections leave GPU controls alone. Per-card
fan curves remain independent. Outside switching, each connection honors its
OC delay after that connection reaches its pool; switches apply OC immediately.

For example, GPU 0 above uses 150 W / 1200 MHz core / 810 MHz memory on Pearl,
then 150 W / 1050 MHz core on `cn/gpu`. Its Pearl memory lock is cleared on the
switch; a field absent from the new effective profile is not a request to retain
the previous algorithm's value. GPU 1 keeps its own profile throughout.
Power limits are watts and clocks are MHz; support for locks, offsets and fan
controls depends on the GPU, driver and OS permissions.

To reuse a profile without profit switching, select it on a fixed algorithm:

```sh
./bzminer --config independent-oc-profiles.txt -a pearl -p stratum+tcp://gulf.moneroocean.stream:10128 -w 4YOUR_MONERO_WALLET_HERE --pass rig1-gpu0~pearl --devices1 0000:23:00 --oc-profile 0000:23:00=gpu0
```

The config equivalent keeps `oc_profiles` and `devices` unchanged, replaces the
GPU 0 pool's `algo` with `pearl`, removes its `mo_algos`, and sets its password
to `rig1-gpu0~pearl`. To change presets later, select another defined name with
`--oc-profile PCI=NAME` or `devices[].oc_profile`; there is no need to repeat all
the individual OC options. Likewise, for fixed CPU RandomX use `algo: "randomx"`,
`devices: "cpu"`, no `mo_algos`, and password `rig1-cpu~rx/0`.
Use plain worker passwords for `mo` connections: `~algorithm` pins belong to
fixed-algorithm connections and are stripped in switching mode.

## Mining several algorithms at once

**One bzminer process mines every algorithm you give it**, each on its own
devices. `-a` takes a list, and a flag's *position in that list* is the number it
carries:

```bash
./bzminer -a pearl,randomx --p1 <pool> --w1 <wallet> --p2 <pool> --w2 <wallet>
```

| flag | algorithm |
|---|---|
| `--p1` `--w1` `--worker1` `--pass1` `--devices1` `--cpu_threads1` | algorithm 1 (`pearl`) |
| `--p2` `--w2` `--worker2` `--pass2` `--devices2` `--cpu_threads2` | algorithm 2 (`randomx`) |

No suffix means algorithm 1, so a one-algorithm command line is unchanged. **Where
a flag sits on the line means nothing — only its number does.** A second `--p1` is
a *failover* pool for algorithm 1, not a second algorithm. `start_multi_algo` in
your download is this, filled in.

**GPUs on one coin, the CPU on another** — the common case, since `randomx` is
CPU-only and `ergo` and `kawpow` are GPU-only:

```bash
./bzminer -a ergo,randomx \
  --p1 stratum+tcp://pool.us.woolypooly.com:3100 --w1 9YOUR_ERGO_WALLET \
  --p2 stratum+ssl://gulf.moneroocean.stream:20128 --w2 YOUR_XMR_WALLET
```

Left unset, the cards are dealt out among the algorithms that can use them and the
CPU's threads are split evenly between the algorithms that mine it, on separate
processors. To place them yourself, `--devices<N>` names each algorithm's cards
and `--cpu_threads<N>` its share of the processor:

```bash
./bzminer -a xelis,ergo \
  --p1 stratum+ssl://us.vipor.net:5177 --w1 xel:YOUR_WALLET --devices1 07:00,09:00 \
  --p2 stratum+tcp://pool.us.woolypooly.com:3100 --w2 9YOUR_ERGO_WALLET --devices2 03:00
```

Addresses rather than numbers, because a card should keep its assignment if
another is added or pulled. Normally a GPU is assigned to one algorithm; two entries of the
same algorithm naming *different* devices are two groups.

Compatible NVIDIA or AMD GPUs can share Pearl+C29 through a registered native dual
route. AMD gfx1100/gfx1201 require at least 15 GiB usable VRAM. Other pairs and
unsupported devices retain ordinary device assignment.

### Pearl + C29 on MoneroOcean

Use `start_pearl_c29.bat` (Windows) or `start_pearl_c29.sh` (Linux). Replace both
wallet placeholders with your XMR payout address; the same address can receive
both payouts. Keep it bare, with worker names in the passwords:

```sh
./bzminer -a pearl,c29 --nvidia 1 --amd 1 --cpu 0 \
  --p1 stratum+tcp://gulf.moneroocean.stream:10128 --w1 4YOUR_MONERO_WALLET_HERE --worker1 "" --pass1 rig1-pearl~pearl \
  --p2 stratum+tcp://gulf.moneroocean.stream:10128 --w2 4YOUR_MONERO_WALLET_HERE --worker2 "" --pass2 rig1-c29~c29
```

The batch file uses `bzminer.exe` on one line. Allow several minutes for startup
calibration. The shared route remains enabled only at or above 100% combined
solo throughput; otherwise the GPU returns to ordinary assignment. No duplicate
device or kernel-selection flags are needed. AMD has no registered shared route.
The macOS example explains that C29 has no Apple GPU backend and exits.

**HiveOS:** select `pearl` (or `pearlhash`) as the main hash algorithm. Use an
XMR wallet, pool `gulf.moneroocean.stream:10128`, password `rig1-pearl~pearl`.
Add this in **Extra config arguments**, replacing the second wallet too:

```text
--a2 c29 --p2 stratum+tcp://gulf.moneroocean.stream:10128 --w2 4YOUR_MONERO_WALLET_HERE --worker2 "" --pass2 rig1-c29~c29 --nvidia 1 --amd 1 --cpu 0
```

`--a2` adds C29 without replacing the main algorithm selected in HiveOS.
`--worker2 ""` keeps the XMR login bare. This example mines on supported NVIDIA and AMD GPUs; CPU mining is disabled.

## Farm on one pool connection (bzproxy)

One bzminer holds the pool connection for an algorithm and serves the work to
every other bzminer on your network — so a farm shows the pool **one** worker, and
the rigs need no route to the internet of their own:

```bash
# the proxy — mines too, and serves port 4100
./bzminer -a cn -p <pool> -w <wallet> --proxy_port 4100

# every other rig
./bzminer -a cn -p bzproxy://<proxy ip>:4100 --worker rig1
```

`start_proxy_<algo>` and `start_worker_<algo>` in your download are those two
lines, filled in.

Each rig is a **light-blue row** in the proxy's tables and dashboard, named by its
`--worker`, with its own hashrate, power, hottest card and shares; the device page
(`[d]`) and the dashboard open a rig's row to show its individual cards. The proxy
can mine on its own devices as well, or on none at all — add `--devices none` for
a box that only proxies.

**Each rig still pays its own dev fee**, and pays it *through* the proxy: the fee
connection is tunnelled out from the rig, which is why a rig with no internet of
its own still works. The proxy signals when its own slice starts so the whole farm
pays in one window rather than each rig at its own hour.

**Keep a real pool behind the proxy on every rig** (a second `-p`): if the proxy
goes away the rig fails over to it and mines it directly, and comes back when the
proxy returns.

The listener is TLS, with a certificate made fresh at every start that the rigs
pin through their handshake — so a rig will not mine through something that is not
really your proxy. On anything but a private LAN, also set `--proxy_pass <secret>`
on the proxy and `--pass <secret>` on each rig. Run the same bzminer version
everywhere: the job format a proxy serves is versioned, and a mismatched rig is
refused rather than fed work it would search wrongly.

The price of the arrangement is that the pool sees one worker for the whole farm,
so **per-rig statistics live in the proxy, not at the pool**.

## Rigs with several GPUs — or several CPUs

Every device mines by default — every GPU **and** the CPU. Three ways to narrow
it: by type, by individual card, and permanently in the config.

### Which devices are which

Every run prints its roster, and each line carries **both** names a card answers
to — its device number and its PCI address:

```
  device: [0] CPU (11 of 12 threads) [cpu]
  device: [1] NVIDIA GeForce RTX 5060 Ti (0000:07:00) [cuda]
  device: [2] NVIDIA GeForce RTX 3060 (0000:09:00) [cuda]
  device: [3] gfx1100 (0000:03:00) [opencl]
```

The number counts **every** device enumerated, so turning one off does not
renumber the rest. The address does not move at all — it survives a card being
added, removed or re-slotted, which is why it is the better one to write into a
config that has to keep working. Both are accepted everywhere below, and the PCI
address may be given in full (`0000:09:00`) or in the short form the console
tables print (`9:0`).

### By type

```
--nvidia --amd --intel --cpu
```

Naming any of them makes those the *only* ones that mine: `--nvidia` mines the
NVIDIA cards and nothing else, `--nvidia --cpu` adds the CPU back. Give a value
instead to change one type and leave the rest alone — `--amd 0` stops AMD mining
without touching anything else. The same lives under `device_types` in
`config.txt`.

### By individual card — `--devices`

For when four identical cards are fine and the fifth is doing something else, or
when you want one card and nothing more. A comma- or space-separated list of
device numbers, PCI addresses, or a mix of the two:

```bash
./bzminer --devices 2          -a xelis -p ... -w ...   # ONLY device 2
./bzminer --devices 09:00      -a xelis -p ... -w ...   # the same card, by address
./bzminer --devices 1,2        -a xelis -p ... -w ...   # only those two
./bzminer --devices 07:00,09:00 -a xelis -p ... -w ...  # the same two, by address
./bzminer --devices !1         -a xelis -p ... -w ...   # every GPU EXCEPT device 1
./bzminer --devices !09:00     -a xelis -p ... -w ...   # every GPU except that card
./bzminer --devices nvidia     -a xelis -p ... -w ...   # only the NVIDIA cards
./bzminer --devices !amd       -a xelis -p ... -w ...   # every GPU except the AMD ones
./bzminer --devices none       -a xelis -p ... -w ...   # no GPU at all (a proxy-only box)
```

A bare list is an **allowlist** — only those cards mine. Entries prefixed `!` are
a **denylist** — everything but those. The two cannot be mixed: `0,!1` reads
equally well as "card 0, and also not card 1" and as "everything except 1, plus
0", so bzminer says so and ignores the list rather than picking one meaning and
mining the wrong cards.

The list takes **types** as well as cards, in either form: `cpu`, `gpu`,
`nvidia`, `amd`, `intel`, plus `all` and `none`. So `--devices nvidia` and
`--devices !amd` are lists like any other, and `cpu` and `!cpu` are spelled the
same way — but read the next paragraph before reaching for those two.

> **`--devices` never turns the CPU off.** It picks among GPUs, so `--devices !cpu`
> does nothing at all: every GPU is already "not the CPU", so every GPU passes and
> the CPU keeps mining. `--devices cpu` is not much better — it excludes every GPU
> and leaves the CPU exactly as it was. To stop the CPU, use `--cpu 0` for the whole
> rig or `--cpu<N> 0` for one algorithm; both are below.

Every card the list excludes says so by name at startup, so a typo shows up as a
missing card with a reason rather than as a rig that is quietly slower:

```
  device skipped (--devices 2): [1] NVIDIA GeForce RTX 5060 Ti (0000:07:00)
  device: [2] NVIDIA GeForce RTX 3060 (0000:09:00) [cuda]
```

`--devices` covers **GPUs only**. The CPU is not a card and has `--cpu` and
[`--cpu_threads`](#how-much-of-the-cpu-mines) of its own — so `--devices 2` picks
one GPU without quietly stopping the CPU half of a Warthog rig. To mine on one
card and nothing else at all, add `--nvidia` (or the matching type) to make the
run GPU-only:

```bash
./bzminer --devices 09:00 --nvidia -a ergo -p ... -w ...
```

It is a setting too, so a mining OS that only lets you edit the config can say the
same thing: `"device_select": "09:00"`.

### For one algorithm only — put its number on the flag

Everything above is **rig-wide**: it takes a device away from every algorithm the
rig mines. On a `-a pearl,randomx` rig that is usually not what you want — `--cpu 0`
there does not free the CPU for RandomX, it stops RandomX dead, which is the
mistake people actually make.

Put the algorithm's number on the flag to change one algorithm instead. The number
is its position in `-a`: the first is 1, and no number means 1, so a
one-algorithm command line never changes.

```bash
./bzminer -a pearl,randomx ... --cpu1 0          # pearl off the CPU; randomx keeps it
./bzminer -a pearl,randomx ... --devices1 !cpu   # the same thing, spelled as a list
./bzminer -a pearl,randomx ... --nvidia2 0       # randomx off the NVIDIA cards
./bzminer -a pearl,randomx ... --devices2 1,2    # randomx on devices 1 and 2 only
./bzminer -a pearl,randomx ... --devices2 none   # randomx mines nowhere here (proxy it)
```

| | whole rig | algorithm 2 only |
|---|---|---|
| Keep it off the CPU | `--cpu 0` | `--cpu2 0` (= `--devices2 !cpu`) |
| Keep it off NVIDIA | `--nvidia 0` | `--nvidia2 0` |
| Keep it off AMD | `--amd 0` | `--amd2 0` |
| Keep it off Intel | `--intel 0` | `--intel2 0` |
| Only these types | `--nvidia --cpu` | `--nvidia2 --cpu2` |
| Not this one card | `--devices !1` | `--devices2 !1` |
| Only these cards | `--devices 0,2` | `--devices2 0,2` |
| Mine it nowhere here | `--devices none --cpu 0` | `--devices2 none` |

`--cpu<N>`, `--nvidia<N>`, `--amd<N>` and `--intel<N>` are shorthand for that
algorithm's `--devices<N>` list, so the two spellings mix freely and the list
vocabulary is the same one as above. Unlike the rig-wide `--devices`, the
per-algorithm list **does** cover the CPU: `--devices2 !cpu` and `--cpu2 0` are
the same instruction.

Rig-wide and per-algorithm are ANDed. A card switched off rig-wide is gone
whatever an algorithm's list says.

In `config.txt` the per-algorithm form is the `devices` field on that algorithm's
`pools[]` entry:

```json
"pools": [
  { "url": "stratum+tcp://pearl-pool:3333",  "wallet": "...", "algo": "pearl",   "devices": "!cpu" },
  { "url": "stratum+tcp://monero-pool:3333", "wallet": "...", "algo": "randomx" }
]
```

In an interactive shell, quote a `!` entry (`'!cpu'`) or the shell reads it as a
history reference. Start scripts and Windows need nothing.

### Permanently, in `config.txt`

`devices[]` is the per-card block, and it holds intensity and overclocks as well
as the on/off switch. Address an entry by `index`, or — better — by `pci`, which
wins where both are present and does not move when the rig changes:

```json
{
  "devices": [
    { "pci": "0000:07:00", "enabled": true,  "intensity": 0 },
    { "pci": "0000:09:00", "enabled": false },
    { "index": 3,          "enabled": true,  "intensity": 20 }
  ]
}
```

bzminer writes `pci`, `name`, `architecture` and `pci_subsystem_id` into each
entry on its first run, so the file ends up saying which card it means without the
rig in front of you.

`device_select` and `devices[].enabled` are **ANDed** — a card turned off in
either place does not mine — so a config can hold the rig's permanent shape while
a `--devices` on the command line narrows one run further.

**Intensity** is how much work one GPU launch is asked for, in units of 65536
nonces, from `1` to `4096`. `0` is auto and means `64` — a ~4M-nonce launch, which
is what every card used before this was configurable, so leaving it alone changes
nothing. Raise it to keep a card busy for longer per launch; lower it to pick up a
new job sooner, to keep a display responsive, or to shorten a launch that is
tripping a driver watchdog. The current value is in the table's `cfg` column, and
`intensity <n>` on the console command line (`c`) changes every device live, with
`0` to put them back on their configured values.

The index counts **every** device enumerated, so disabling one does not renumber
the others.

### How much of the CPU mines

**By default bzminer does not mine on every thread.** It holds back two processors
on anything above 8 threads, and one from 4 up. A CPU miner runs every worker flat
out, so mining all of them leaves the miner's own threads — the watchdog, the
telemetry poll, the console, the pool sockets — fighting workers for a processor,
and the machine feels frozen. On a small box it is worse than a feeling: a
12-thread rig mining Warthog stopped answering SSH entirely, because `sshd` could
not get scheduled either. The cost of holding two back is a percent or two; the
benefit is a rig you can still log into.

```bash
--cpu_threads 12               # mine on 12 threads (bzminer 1.x's option, same meaning)
--cpu_threads -4               # mine on 28 threads when 32 are available
--cpu_threads 0                # auto — the default described above
--cpu_affinity 0-7,16,18       # mine on exactly these processors
```

`--cpu_affinity` **takes precedence** over `--cpu_threads`: it names the
processors outright, so a count alongside it could only disagree. Whatever is left
over — the processors not mining — is where the miner's own threads are pinned.
Negative counts subtract from the logical processors available at launch, with
a minimum of one mining thread. Both are also config settings (`cpu_threads`,
`cpu_affinity`), and `t` / `T` move the count live.

If you want every thread mining, ask for it: `--cpu_threads <all of them>`.

Multi-socket machines are detected properly: bzminer reads the real topology —
packages, cores, threads, NUMA nodes and cache layout — and prints it at startup.
CPU mining threads are placed with that layout in mind rather than scattered, so a
dual-socket box does not spend its time moving work between NUMA nodes.

## Configuration

Three ways to say the same thing. The command line always wins:

```bash
./bzminer -a xelis -p stratum+ssl://host:5177 -w <wallet>   # pool flags
./bzminer --set http_port=8080                              # any setting, by path
./bzminer --config myrig.txt                                # a config file
```

A `config.txt` next to the binary is picked up automatically, and the log says
which file it read. Everything a rig owner can change is reachable from both the
command line and the config file — there is nothing you need an environment
variable for.

`bzminer --config-doc` prints a fully commented template of every setting —
generated from the binary itself, so it can never describe an option your build
does not have. `--print-config` prints the resolved settings as JSON, and
`--save-config` writes them, after all three layers, to `config.effective.json`.

Anything bzminer does not recognise is reported rather than ignored, so a flag
that has been renamed shows up as a warning at startup instead of silently doing
nothing. bzminer 1.x's start scripts run as they are: `-p` is the pool URL as it
always was, and the underscore spellings (`--oc_power_limit`, `--oc_fan_speed`,
`--cpu_threads`, `--warthog_verus_hr_target`) are accepted and mapped. The one
flag that changed meaning is **`-o`, which now selects the console screen** — a
URL passed to it is still taken as a pool, with a warning saying so.

## Every command-line option

Printed by the binary itself, so this list cannot describe a flag your build does
not have. Same text as `bzminer --help`.

```
bzminer - GPU/CPU cryptocurrency miner

Usage: bzminer [options]

Run modes:
  --dmon                  Device-monitor mode: local metrics + web dashboard only (no mining)
  --cpu-info              Print CPU topology + live metrics, then exit
  --gpu-info              Print NVIDIA GPU (CUDA) devices, then exit
  --ram-info              Print memory modules, DRAM timings + SMBus diagnostic, then exit
  --list-metrics          List every available metric (backends + per-device, incl. vendor), then exit
  --list-columns          List every console-table column name (metrics / device_columns /
                          mining_columns), incl. this rig's vendor keys, then exit
  --list-coins            List the coins bzminer can price, then exit
  --list-algos            Print this build's algorithms + dev fees as JSON, then exit
  --list-plugins          Print this build's plugins (static + dynamic) as JSON, then exit
  --list-utilities        List hardware utilities and availability on this host
  --utility <id>          Run one named utility and exit (Linux/root where required)
  --startup-utility <id>  Run a utility before mining; repeat for several actions
  --build-info            Print version + whether release secrets were set; exit 3 if not
  --pawnio-dump           Dump the RyzenSMU PM-table (Zen4 per-CCD offset capture), then exit
  --print-config          Print the resolved settings as JSON, then exit
  --config-doc            Print a commented config.txt template, then exit
  --bench, --test         Mine each algorithm's in-process bench job: no pool, no
                          network (default algo xelis; select with -a)
  --benchmark [diff]      Mine a local stratum server over real TCP through the
                          algorithm's own pool client (default algo xelis; select
                          with -a). With no [diff] each algorithm serves the share
                          target of its --bench job, so both modes do the same work.
                          [diff] is in the algorithm's POOL units - what its pools
                          mean by a difficulty, which differs between algorithms (see
                          its plugin's README). Algorithms of the sha256d, cn,
                          randomx, quantus and bramring plugins have no benchmark
                          server: they mine their --bench job and ignore [diff] and
                          --benchmark-job-interval
  --test-dev-fee <s>[:<s>]
                          Dev-fee TEST CYCLE: mine for you <s> seconds, then for the
                          algorithm's author, and repeat. `--test-dev-fee 30` is 30
                          seconds each way; `30:10` sets the legs apart. The real
                          schedule pays the fee as a time debt - first slice five
                          minutes in, next an hour later - so this is how you watch a
                          whole cycle without waiting out an afternoon. It only ever
                          pays MORE than the declared fee: a split that would come to
                          less has its dev leg raised until it does not
  --cpu-metrics <0|1>     Collect CPU telemetry (default 1; 0 skips the CPU sensors)
  --tui-width <n>         Console width in characters (0 = follow the terminal)
  --tui-height <n>        Console height in rows (0 = follow the terminal)
  --hashrate-window <s>   Seconds the reported hashrate averages over (default 30;
                          higher is steadier, lower reacts to a change sooner)
  --disable_sse           Pretend this CPU has no SSE4.1/AES/PCLMUL, nor anything
                          above it - for measuring the portable path
  --disable_avx2          ... no AVX/AVX2 (so no VAES or AVX-512 either). This is
                          how to measure the AVX2 path on a newer CPU
  --disable_avx512        ... no AVX-512, and no AMX with it
  --disable_vaes          ... no VAES/VPCLMULQDQ
  --disable_amx           ... no AMX
  --no-bc250-gpu          AMD BC-250: release any forced shader clock and leave the stock 1500 MHz
  --no-bc250-cpu          AMD BC-250: leave 2 of the 8 CPU cores switched off
  --bc250-cu              AMD BC-250: enable all 40 compute units (24 ship enabled), live at
                          startup, root only. Off by default: the 16 extra CUs are defective
                          on some boards and fault only under load - stress test before trusting
  --bc250-gpu-clock <mhz> AMD BC-250: pin the shader clock, 500-2000 MHz (stock 1500). Without it
                          the clock is left to the OS: an mmpOS/HiveOS overclock or a governor
                          applies as set. 1800 measured +6.8% janus for +10% power; 2000 +3.4%
                          more for +34%; below 1500 buys heat and power back on a packed chassis
  --bc250-gpu-mv <mv>     AMD BC-250: forced GPU core voltage, 700-1000 mV. Default: derived
                          from the clock (900 mV at 2000 MHz, ~855 at 1800), which measured
                          the same hashrate as 1000 mV for 49 W less; 800 hung the board
  --disable_huge_pages    Allocate with ordinary pages, to measure what huge pages
                          are actually worth on this rig
  --stall-guard <on|off>  Restart mining when the pool credits nothing for a long time
                          (the longer of --stall-min-idle-s, default 900, and
                          --stall-gap-multiple, default 20, x the expected share time =
                          difficulty / hashrate) or a card adds no hashes for
                          --worker-hang-s (default 300, 0 = off). off disables both
  --worker-kill-s <s>     Then restart the miner process if that restart did not clear
                          it (default 900, 0 = off). See stall_guard.* in --config-doc
  --watchdog-restarts <n> Restarts of a crashing worker before the watchdog gives up
                          (default 5; 0 = never). A worker that ran 10 minutes or
                          more resets the count.
  --duplicate-devices <n> Additional instances of each CPU/GPU (0..63; default 0).
                          Per-device override: devices[].duplicates (-1 = inherit).
  --duplicate-device <id>=<n> Override one physical device; repeat for more devices.
                          Example: --duplicate-device 33:0=1 --duplicate-device 255:0=0
  --intensity <n>         GPU mining intensity for every device that does not set its
                          own devices[].intensity (0 = auto). Units of 65536 nonces
                          per launch; shown as i<n> in the mining table's cfg column
  --cpu_threads <n>       How many CPU threads mine (0 = auto, which leaves one or
                          two for everything else so the machine stays usable)
                          A negative value reserves logical processors (-4 uses
                          28 of 32) and leaves at least one mining thread
  --cpu_affinity <list>   Which processors mine: 0-7,16,18. Takes precedence over
                          --cpu_threads; the rest run the miner's own threads
  --benchmark-job-interval <ms>  Keep each deterministic benchmark job this long
                          (1000 or more; default 600000; use 4000 to stress
                          stale-job handling). --benchmark only
  --no-watchdog           Disable watchdog supervision/restarts (debugging)
  -h, --help              Show this help, then exit
  -V, --version           Print version, then exit

Display:
  -o, --output <name>     Console front-end: log (scrolling) | tui | monitor | a plugin
                          (-O too. A URL given to -o is taken as a pool, with a warning)
  -I, --interval <ms>     Metric/snapshot cadence (default 1000; feeds log/tui/monitor/web)
  --log-table-interval <ms>  How often the 'log' output reprints the device table
                          (default 30000; 0 = every snapshot)
  --tui-interval <ms>     How often the 'tui' dashboard redraws (default 400)

  PLUGINS define flags of their own, which cannot be listed here - bzminer does not
  know what an installed plugin accepts. Any --flag bzminer does not recognise is
  passed through for a plugin to read, and warned about if none does. See the
  plugin's README; e.g. out_device adds --device-select, --device-metrics and
  --device-interval. `--list-plugins` shows what is installed.
  --metrics <list>        Columns/groups to show (comma/space list; the active output defines
                          the names). Groups expand to all matching sensors, e.g. 'temps',
                          'pcie', 'clocks', 'powers', 'volts', 'currents',
                          'utilization', 'counters', 'performance', 'memory', 'timings', 'all'.
                          '--metrics ?' lists every group and live metric.
  --device-columns <list> Columns on the mining screen's DEVICE table (same vocabulary as
                          --metrics; default free,total,core,mem,fan,power,temp)
  --mining-columns <list> Columns on the MINING table: id, name, cfg, shares, accepted,
                          rejected, pending, stale, errors, eff, profit, poolhr, hr, avghr, power, temp,
                          fan, core, mem, tbs (measured time between shares), status
                          (default id,cfg,tbs,shares,eff,profit,poolhr,hr,status)
  --list-columns          List every column name the three tables accept here, then exit
  --unlock-bc250-cu       AMD BC-250: enable all 40 CUs (24 by default), then exit.
                          Needs root; live, no reboot or reload. A normal run does
                          the same when started with --bc250-cu.
  --restore-bc250-cu      AMD BC-250: put the factory 24 CUs back, then exit
  --color / --no-color    Force ANSI color on/off (default: auto-detect a terminal)

Devices:
  Every flag here is RIG-WIDE: it takes the device away from every algorithm
  the rig mines. To take it away from ONE algorithm of several, put the
  algorithm's number on the flag (--cpu2 0, --devices2 !1) - see Configuration.
  --nvidia / --amd / --intel / --cpu [0]
                          Which device TYPES may mine. NAMING a GPU type is an ALLOWLIST:
                          only the named types mine (`--nvidia --cpu` = NVIDIA and the
                          CPU, nothing else; `--amd` = AMD only, so the CPU stops). A
                          value of 1 changes nothing - `--amd 1` is `--amd`. Only 0
                          DENIES: `--amd 0` turns AMD off and leaves the rest alone.
                          `--cpu` on its own ADDS the CPU and never removes a GPU (the
                          1.x meaning, which mining OS profiles still use); `--cpu 0`
                          stops it. No flags at all = mine everything
  --igpu [0]              Integrated GPUs (a CPU's built-in graphics). A filter across
                          the vendors: `--igpu 0` (or `--devices !igpu`) keeps them out
                          and leaves every discrete card alone. Bare `--igpu` mines on
                          the integrated GPUs only
  --devices <list>       Which GPUs mine, by device number or pci id (comma or space
                          separated). Bare entries are an ALLOWLIST - only those mine -
                          and '!' entries a DENYLIST; the two cannot be mixed:
                            --devices 0,2       only devices 0 and 2
                            --devices 29:0      only that card, by pci id
                            --devices !1        every GPU except device 1
                            --devices none      no GPU at all (a proxy-only rig)
                          The startup roster prints both ids for every device found.
                          GPUs only - the CPU has --cpu / --cpu_threads of its own
  --bandwidth-test [arg]  Measure each GPU's host<->device PCIe bandwidth at startup, for
                          algorithms that stream results off the GPU (warthog) - they use
                          it to tell an x16 slot from a x1 riser; others skip it.
                          on | off | <MiB buffer size>; default on, 64 MiB
  --no-bandwidth-test     Skip it (saves ~1s per GPU at startup)
                          --devices above is the per-card form; devices[].enabled =
                          false in config.txt does the same thing permanently (an index
                          counts every device enumerated, so disabling one does not
                          renumber the rest, and devices[].pci matches instead when set)

Overclocking (NVIDIA; every knob needs administrator on Windows, root on Linux):
  --oc-power-limit <W>            Board power cap. Outside the card's range it is set
                                  to the card's minimum or maximum, and the log says so
  --oc-core-clock-offset <MHz>    Persistent VF-curve offset for the core
  --oc-memory-clock-offset <MHz>  Same for memory
  --oc-lock-core-clock <MHz>      Pin the core clock instead of letting boost wander
                                  (0 = unlock)
  --oc-lock-memory-clock <MHz>    Pin the memory clock (0 = unlock)
  --oc-lock-core-voltage <mV>     Run the locked core clock at this voltage (needs
                                  --oc-lock-core-clock. NVIDIA, Windows and Linux: unlocks below
                                  VBIOS Vmin, pins hardware rail floor/cap, and holds clock.
                                  Intel Arc: rewrites the card's voltage curve, and needs
                                  --oc-accept-intel-waiver; console: oc clock=1305 voltage=700)
  --oc-core-voltage-offset <mV>   Offset the whole core voltage curve, negative =
                                  undervolt (-50); no clock lock needed. AMD RDNA2 and newer,
                                  range is the card's own. NVIDIA: becomes the core offset
                                  that undervolts at most that many mV anywhere in the
                                  card's range (less lower down), -250..0 (console: oc vo=-50)
  --oc-xbar-ratio <ratio>         Dual-rail NVIDIA (RTX 3080/3090, 5070 Ti/5080/5090):
                                  crossbar (XBAR) clock ratio, 0.1..1.2 (0 = stock;
                                  console: oc xbar=0.6)
  --oc-xbar-min-voltage <mV>      Dual-rail NVIDIA: crossbar/MSVDD minimum voltage floor in mV,
                                  e.g. 675 (0 = stock; console: oc xbarmv=675)
  --oc-fan-speed <spec>           Either a fixed duty ('60') or a temperature curve:
                                    t:<target>[<min>-<max>]   keep the CORE at <target> C,
                                                              fan within <min>..<max> %
                                    th:<target>[<min>-<max>]  the same for the HOTSPOT
                                    tm:<target>[<min>-<max>]  the same for MEMORY temp
                                  Both may be given - whichever wants more fan wins:
                                    --oc-fan-speed "t:60[25-75] tm:80[50-100]"
  --oc-fan-aggressiveness <1-10>  How hard a fan curve chases its target: 1 gentle and
                                  quiet, 10 fast (default 5). One curve can set its own
                                  with a:<n>: --oc-fan-speed "t:60[25-75] a:8"
  --oc-accept-intel-waiver        Intel Arc: you accept Intel's overclock waiver (a shorter life for
                                  the card), which Intel requires before any voltage change
  --oc-power-tuner                NVIDIA: undervolt at the locked core clock for TH/W, giving up at
                                  most --oc-power-tuner-loss % of the rate (default 4.5); needs
                                  --oc-lock-core-clock. Saved in power-tuner.json; restarts while
                                  tuning are normal. --oc-power-tuner-reset tunes again
  --oc-delay-ms <ms>              Apply the overclock <ms> after the pool connects, not at
                                  startup (0 = at startup)
  --oc-reset [true|false]          Reset before OC; false also disables automatic switch resets
                                  Put every card back to driver defaults FIRST (offsets
                                  cleared, clocks unlocked, power default, fan automatic).
                                  Use alone to undo settings a killed run left behind
  Every value may be one number for all cards, or a per-device list ('160,180').
  bzminer 1.x's --oc_* spelling (underscores) is accepted for all of these.

Earnings (profit per day in the mining table, the earnings screen and the web dashboard):
  --electricity-cost <cost>     What a kWh costs you, e.g. 0.13. Without it revenue is shown
  --earnings-interval <min>     Minutes between lookups of the coin's price, difficulty and
                                block reward (30..10080, default 180). 0 = never look them up
  --earnings-coin <coin>        The coin you mine when several share the algorithm, e.g. rvn for
                                kawpow (--list-coins). Comma-separated for several algorithms
  --currency <code>             Currency for prices and for --electricity-cost (default USD)
  --coin-price <price>, --coins-per-th <yield>, --revenue-per-th <amount>
                                Your own figures in place of the looked-up ones
  --pool-fee <percent>          Pool fee (0 to below 100)
  --psu-efficiency <percent>    Power supply efficiency (0.01 to 100)

OC sweep (one GPU and one fixed algorithm):
  --oc-sweep                    Test OCs locally, or supply -p on the command line for a live pool.
                                Explicit settings such as --oc-lock-memory-clock 810 stay fixed.
  --oc-sweep-seconds <s>        Length of one trial, warmup included (10..3600, default 90)
  --oc-sweep-mode <mode>        quick, normal (default), exhaustive
  --oc-sweep-target <target>    auto (profit with prices, otherwise efficiency), profit,
                                balanced, efficiency or hashrate
  --oc-sweep-max-temp <C>       GPU temperature limit (40..95, default 80)
  --oc-sweep-max-power <W>      Power limit (0 for automatic, up to 5000)
  --oc-sweep-limit-<knob> <min>:<max>
                                Only try values in this range. Either end may be left out, e.g.
                                --oc-sweep-limit-core-clock 1200:1800 or :1800. Knobs:
                                core-clock, memory-clock, core-offset, memory-offset (MHz),
                                power (W), core-voltage, voltage-offset, xbar-min-voltage (mV)
                                and xbar-ratio. Voltages, the memory offset and XBAR are only
                                searched when they have a range. XBAR needs a minimum and goes
                                down from stock: --oc-sweep-limit-xbar-ratio 0.6: with
                                --oc-sweep-limit-xbar-min-voltage 675: tries the two together.
                                On AMD the clocks are the card's highest clocks
  --oc-sweep-output <dir>       Report directory (default oc-sweeps)
  --oc-sweep-apply              Keep mining with the selected OC on a live pool
  --oc-sweep-price-check <min>  After the sweep, look the coin's price, difficulty and reward up
                                again this often and move to whichever confirmed OC now earns
                                most, without sweeping again (default 60, 0 = off). Needs
                                --oc-sweep-coin, with --oc-sweep-apply or --oc-sweep-use
  --oc-sweep-use <which>        Mine normally with a saved sweep's winner: latest (each card's
                                newest finished sweep), identical (the same, and a card without
                                one uses a sweep of the same model) or the path of a sweep.json
  --oc-sweep-list               Print the overclocks the sweeps found and the saved ones, each
                                with the --oc-* options that set it, then exit. Reads
                                --oc-sweep-output. --oc-sweep-list-all shows every finished
                                sweep, not just each card's newest per algorithm
  --oc-sweep-new                Start over. By default a sweep that a crash or a stop left
                                unfinished continues when the same command is run again, without
                                the overclock that crashed
  --oc-sweep-retry-unstable     Try overclocks again that crashed this card in earlier sweeps
  --oc-sweep-reboot             Start bzminer again when the PC boots until the sweep ends, and
                                restart the PC if a trial costs it the card. Needs root, or an
                                administrator on Windows
                                WARNING: trying overclocks can crash the GPU driver or freeze
                                the PC. Every finished trial is saved
  --oc-sweep-recalculate <file> Reprice a saved sweep.json without mining
  --electricity-cost <cost>     Cost per kWh. For profit, add one of the three below
  --oc-sweep-coin <coin>        Look up the coin's price, difficulty and block reward now,
                                e.g. prl (--list-coins shows them all)
  --oc-sweep-currency <code>    Currency for that price (default USD). Electricity uses it too
  --revenue-per-th <amount>     Gross daily revenue per TH/s in the same currency, or use
                                --coin-price <price> and --coins-per-th <daily yield>

Logging:
  --internal-log          Also show DEVELOPER lines: kernel tile shapes, operand
                          layouts, per-share prover timings. They are for whoever
                          wrote the kernel, not whoever is running it, so they are
                          off at every user level. This is also the only way to
                          `trace`, which carries nothing else.
  --log-level <level>     network | debug | info (default) | warn | error
                          `network` shows the exact pool/stratum wire messages
  --logfile <file>        Write the log to <file> instead of bzminer.worker.log. There
                          is always a file log; this only changes its name/path.
                          It holds what the `log` SCREEN holds - the lines AND the
                          periodic tables - whichever screen you are watching.
  --logfile-level <level> the same, for the LOG FILE only. Empty = follow --log-level,
                          including the live [+/-] keys. Setting it PINS the file:
                          `--log-level info --logfile-level debug` keeps the screen
                          readable and still writes a file worth sending to support.
  --logfile-mode <mode>   append (default) | overwrite | timestamp. `timestamp` keeps
                          every run: bzminer.worker.<date>_<time>.log
  --monitor-logfile <f>   Write the MONITOR screen's sensor table to <f>, one block per
                          sample, ONLY while that screen is being viewed. Unset = off.
  --monitor-logfile-mode  append (default) | overwrite | timestamp, for that file
  -v, -vv, -v2 ...        More verbose (each step toward network; -v2 == -vv)
  -q, -qq, -q2 ...        Quieter (each step toward error)
  --log-wire-max <n>      In `network` logs, elide any single field longer than n chars
                          (default 256). Long values become <elided, N chars> and runs of
                          unprintable bytes become <binary, N bytes>; the rest of the
                          frame is logged exactly as sent. 0 = raw, nothing removed.

Configuration:
  --config <path>         Config file to load (default: config.txt). A file that does
                          not exist is skipped with a warning
  --auto-update <value>   Signed executable update: off, latest, or version tag
  --set <path>=<value>    Override any setting below (e.g. --set http_port=8080)
  --<path> <value>        Same as --set, as a flag (dashes map to '_')
  --save-config           Write the resolved config to config.effective.json
  -a, --algo <algo>[,..]  The algorithm(s) to mine. A comma list mines them ALL AT
                          ONCE, each on its own devices: the first is algorithm 1,
                          the second 2, and so on (--a1/--a2 name them singly)
  -a mo                   MoneroOcean profit switching. Each mo pool is one connection
                          and the pool picks that connection's algorithm. Two mo pools
                          mine at once: -a mo,mo --devices1 gpu --mo-algos1 pearl,cn,c29
                          --devices2 cpu --mo-algos2 randomx. Password worker~algo is a
                          pin and is not sent.
  --mo-algos <list>       Algorithms every mo pool offers, unless that pool sets its
                          own with --mo-algos<N>. Empty: kawpow, ergo, etchash, cn/gpu,
                          pearl, c29. cn means cn/gpu
  --mo-dual [2..6]        Opt in to solo/dual profit switching on GPU connections.
                          Freshly measure solos, then pairs of the top 2 (default)
                          profitable algorithms with interleaved solo controls.
                          Requires current pool pricing and matching device rosters.
                          --set mo.dual_seconds=30 sets each measured window;
                          mo.dual_gain_percent=3 sets the required payout gain.
  --oc-profile <name>     Select a named oc_profiles preset; DEVICE=NAME selects
                          one card (PCI id or ordinal). Works with fixed mining too.
                          Define with --set oc_profiles.NAME.oc.power_limit=200
                          and --set oc_profiles.NAME.oc_algos.pearl.lock_memory_clock=810
  --oc-algo <algo> k=v..  Clocks used while that algorithm mines. Same fields as
                          oc_algos in config.txt, short or long: power (power_limit),
                          clock (lock_core_clock), core (core_clock_offset), mem
                          (lock_memory_clock), mem_offset, voltage, fan.
                          --oc-algo pearl power=600 clock=2400 core=+400 mem=810
                          --oc-algo cn/gpu power=600 mem=13801
                          See also --mo-cache, --mo-min-time, --mo-benchmark-seconds,
                          --mo-rebenchmark
  -p, --pool, --url <url> Add a pool for algorithm 1. Repeat for backups: the first
                          is the primary, the rest are rotated through on
                          disconnection. --p2 <url> is algorithm 2's pool list
  -w, --wallet <addr>     Payout wallet (--w2 for algorithm 2)
  --worker <name>         Worker/rig name (login sent to the pool: wallet.worker)
  -u, --user <user>       LEGACY combined login (use --wallet/--worker instead)
  --pass <pass>           Pool password (NOTE: -p is the pool URL)
  --ssl-verify            Verify the pool's TLS cert (stratum+ssl; default off)
  --devices<N> <list>     Which devices mine algorithm N: numbers, pci ids, or the
                          types cpu, gpu, nvidia, amd, intel - bare = only those,
                          '!' = all but those, none = nothing (a proxy-only algorithm):
                            --devices2 !cpu     algorithm 2 stays off the CPU; the
                                                other algorithms keep it
                            --devices2 nvidia   algorithm 2 mines on the NVIDIA cards only
                            --devices2 !1       ...on everything but device 1
                            --devices2 none     ...on nothing here (proxy it, or park it)
                          Unset = every device the algorithm can use. A device mines
                          any number of algorithms side by side; to keep them on
                          different cards, give each its own --devices<N>
  --cpu<N> / --nvidia<N> / --amd<N> / --intel<N> / --igpu<N> [0]
                          The same, as the Devices flags above with a number: --cpu2 0
                          keeps algorithm 2 off the CPU (= --devices2 !cpu), --nvidia2
                          --cpu2 = only those types for algorithm 2. Without the number
                          they are rig-wide, and --cpu 0 stops the CPU for EVERY
                          algorithm - which is the usual mistake
  --cpu_threads<N> <n>    Algorithm N's share of the CPU when it is shared; unset =
                          an even split of the rig's --cpu_threads budget. Placed on
                          unused processors first, overlapping only once they run out
  --cpu_affinity<N> <l>   ...or algorithm N's processors, named outright
  --proxy_port<N> <port>  Be the farm's PROXY for algorithm N: keep the one pool
                          connection and serve its work to other bzminer instances
                          started with `-p bzproxy://<this host>:<port>`. Their shares
                          go upstream from here and each instance is a light-blue row
                          in the tables here. The port is TLS. Each rig keeps its own
                          dev fee and pays it through a tunnel this proxy opens to the
                          fee pools, so the rigs need no internet of their own. Mine on
                          this rig's own devices too, or on none (--devices none)
  Every flag above takes the same <N> suffix: no suffix means algorithm 1, so a
  one-algorithm command line is unchanged. WHERE a flag sits on the line means
  nothing - only its number does. bzminer 1.x's --a1/--p1/--w1/--r1/
  --pool_password1/--pool_devices1 are the same flags.
  --proxy <url>           Route all pools through a SOCKS5 proxy: socks5://[user:pass@]host:port
  --proxy_bind <addr>     Address the --proxy_port listener binds (default 0.0.0.0)
  --proxy_pass <pass>     Password instances must give to connect to this proxy (their
                          --pass); empty = any instance that can reach the port
  --disable_udp           Stop announcing this rig on UDP 4014 and stop listening for
                          other bzminers. That announce is what fills the web UI's farm
                          view: every instance on the network, their combined hashrate
                          and power, and a link to each one's dashboard
  --plugin-update <mode>  Auto-download/update plugins: on | off | auto (lite=on, full=off)
  --plugin-manifest <url> Override the plugin manifest URL (beta channel / testing)
  --pool <index|[0,2]>    ...or, given a number instead of a URL, which configured
                          pool(s) to activate; [] = monitoring mode
  --force_algo <algos>    Override the pools' algorithms, whatever wrote them: one
                          name for pool 0, or a list - pearl,randomx or [pearl,randomx]
                          or two words - for one pool each, in order. Also a
                          top-level config.txt option (a string or a JSON array),
                          which is where a mining OS whose UI lacks the algorithm
                          wants it
  --pearl-mode <k3|x8>    Pearl V3 on supported CUDA cards. The default k3 uses CPU
                          planning. Choose x8 to skip K3 planning and save CPU time
  --pearl-k3-bmult <n>    B slabs per K3 attempt (0 = automatic, 1..16 = explicit)
  --pearl-cmp-k3 <0|1>   Experimental signed search on the 40 GiB CMP 170HX (default 0)
  --cu-kernel [algo=]<f>  Override with an offline-compiled CUDA .cubin
  --cl-kernel [algo=]<f>  Override with an OpenCL .spv or native .bin
                          (source/PTX overrides are not accepted)

Settings (set in config.txt, or with --set <path>=<value>):
  oc_profile                 Default named OC preset. CLI: --oc-profile NAME; per-card selection: --oc-profile PCI=NAME. Both fixed mining and profit switching use it
  oc_profiles                Reusable presets: {"eco":{"oc":{"power_limit":"200"},"oc_algos":{"pearl":{"lock_memory_clock":"810"}}}}. Selected preset fields override global oc/oc_algos; explicit devices[] knobs win
  oc_algos                   Per-algorithm OC defaults, also used outside profit switching. Example: {"pearl":{"power_limit":"200"}}. CLI: --oc-algo pearl power=200
  log.level                  Log verbosity: network, debug, info, warn, or error (network = the exact pool/stratum wire messages). `trace` is developer detail and is reached only with --internal-log; a config that still says trace is read as network
  log.file                   Write the log to this file instead of bzminer.worker.log. There is always a file log; this only changes its name/path
  log.file_level             Verbosity of the LOG FILE, when it should differ from the console. Same names as `level`. Empty = follow `level`, INCLUDING live changes from the [+/-] keys. Set this to pin the file: e.g. file_level debug with level info keeps the screen readable while still capturing a file worth sending to support (CLI: --logfile-level)
  log.file_mode              What to do with an existing log file: append (default - what bzminer has always done), overwrite (truncate, so the file is only this run), or timestamp (leave it and open bzminer.worker.<date>_<time>.log, keeping every run). A watchdog RESTART never truncates - it would delete the crash that caused it - so overwrite appends from the second worker onwards. CLI: --logfile-mode
  log.monitor_file           Write the MONITOR screen's sensor table to this file, one block per sample. Only while that screen is being viewed - on any other output there is nothing of its to record. Empty (default) = no monitor log. CLI: --monitor-logfile
  log.monitor_file_mode      The same three choices as `file_mode`, for the monitor log. Separate so a rolling appended miner log can sit beside a timestamped file per monitoring session. CLI: --monitor-logfile-mode
  log.wire_max               Longest single field kept in a `network`-level wire log line, in characters. Anything longer becomes "<elided, N chars>" and runs of unprintable bytes become "<binary, N bytes>" - the rest of the frame is logged exactly as it went over the wire, so a Pearl share's ~140 KB proof no longer buries the frames either side of it. 0 prints raw frames with nothing removed. CLI: --log-wire-max
  network.timeout_ms         Pool / network socket timeout, in milliseconds
  network.reconnect_ms       Delay before reconnecting after a disconnect, in milliseconds
  network.primary_probe_s    Seconds between primary-pool probes while using a fallback pool; values below 5 use 300
  network.proxy              Route all pool connections through a SOCKS5 proxy: socks5://[user:pass@]host:port (empty = direct). CLI: --proxy
  plugins.update             Auto-download/update plugins from the manifest: auto|on|off (auto = on for the lite build, off for the full build). CLI: --plugin-update
  plugins.manifest_url       Override the plugin manifest URL (empty = built-in GitHub default + bzminer.com fallback). CLI: --plugin-manifest
  backends.cpu               Enable the CPU compute backend
  backends.cuda              Enable the CUDA compute backend
  backends.opencl            Enable the OpenCL compute backend, including legacy AMD GPUs with compatible kernels
  backends.metal             Enable the Metal compute backend
  backends.opencl_include_owned_devices Expose OpenCL devices normally owned by CUDA or Metal; disable the other backend to avoid mining a GPU twice
  pearl.mode                 Pearl V3 on supported CUDA cards. The default k3 uses CPU planning. Choose x8 to skip K3 planning and reduce CPU use. Set with --pearl-mode
  pearl.k3_bmult             Number of B slabs per K3 attempt. Use 0 for automatic selection or 1..16 to reuse each plan across that many slabs. Larger values use more GPU memory. Set with --pearl-k3-bmult
  pearl.cmp_k3               Experimental signed search for the 40 GiB CMP 170HX in k3 mode. Use 1 to enable. Set with --pearl-cmp-k3
  quantus.cuda_batch         CUDA hashes per launch; null selects the device default
  quantus.cuda_block         CUDA block size; null selects the kernel default
  quantus.cuda_affine        Custom CUDA kernel layout (0 generic, 1 affine, 2 prepared affine); use null for bundled images
  quantus.opencl_affine      Custom OpenCL kernel layout (0 generic, 1 affine, 2 prepared affine); use null for bundled images
  quantus.double_buffer      CUDA double buffering; null selects the qualified RTX 4090 default
  quantus.cancel_speculative CUDA speculative cancellation; null selects the qualified RTX 4090 default
  quantus.cancel_current     CUDA current-work cancellation; null selects the qualified RTX 4090 default
  quantus.auth_token_file    QUIC authentication token file; takes precedence over auth_token
  quantus.auth_token         QUIC authentication token; empty uses the configured wallet
  quantus.tls_pin_file       QUIC server certificate SHA-256 pin file; takes precedence over tls_pin
  quantus.tls_pin            QUIC server certificate SHA-256 pin in hex
  safety.max_temp_c          Pause a GPU (mining stops on that card only, auto-resumes when it cools) when its core or hotspot temp exceeds this, in C. 0 = off
  safety.max_power_w         Pause a GPU when its board power exceeds this, in W. 0 = off
  safety.max_current_a       Pause a GPU when its 12VHPWR CONNECTOR current (aggregate of all pins, not per-pin) exceeds this, in A. NVIDIA Blackwell on Windows only. 0 = off
  safety.max_pin_current_a   Pause a GPU when its WORST SINGLE 12VHPWR pin exceeds this, in A - the connector failure mode the aggregate cannot see. Needs per-pin shunts: ASUS ROG Astral RTX 5080/5090 on Windows only. 0 = off
  safety.max_pin_imbalance_a Pause a GPU when the difference between its highest- and lowest-current 12VHPWR pins exceeds this, in A. ASUS ROG Astral RTX 5080/5090 on Windows only. GPUProbe's sample alarm uses 5.5 A. 0 = off
  safety.sustain_s           How long a card must stay over a limit before it is paused, in seconds (rejects transient spikes)
  safety.resume_margin       Resume only once the value drops to (limit - this), in the tripped limit's unit (C/W/A) - hysteresis so it does not flap
  safety.resume_s            And stayed under the resume point this long, in seconds
  stall_guard.enabled        Restart mining (device implementations rebuilt, pools reconnected) when the rig is connected and reporting a hashrate but the pool credits no shares, or a card stops adding hashes (worker_hang_s). false = off: mining is never restarted for a stall. Every restart line names the setting that caused it. CLI: --stall-guard on|off
  stall_guard.min_idle_s     Never act before this long without an accepted share, in seconds - the floor under gap_multiple. CLI: --stall-min-idle-s
  stall_guard.gap_multiple   Nor before this many times how long a share SHOULD take here - the measured mean interval between this algorithm's shares, or what the difficulty predicts (the est. tbs under the table) until two shares exist to measure one - whichever wait is longer. Shares are Poisson-distributed, so a genuine gap this long has probability e^-20. Lower it to detect a stall sooner on a rig whose shares are hours apart, at the cost of restarting a merely unlucky one. CLI: --stall-gap-multiple
  stall_guard.cooldown_s     Minimum seconds between two recoveries
  stall_guard.max_ineffective Give up after this many recoveries in a row that produced no accepted share - a restart loop mines less than a stall. 0 = never give up
  stall_guard.worker_hang_s  The OTHER signal: a device thread that has stopped hashing at all (no completed batch, so not one hash added) while the rig is mining and that card is not parked. Try a restart after this many seconds. Must clear the longest legitimate silence a device can have, which is a BUILD - a DAG, a kernel load, a PCIe probe - not a search. Counts HASHES, not shares: a healthy card adds some every batch at any pool difficulty, so unlike the share rule this window does not grow with the expected share time. When the power tuner is running, the point in force when the card stopped is counted as a fault. 0 = off. CLI: --worker-hang-s
  stall_guard.worker_kill_s  And if that did not help, or did not finish - a thread wedged inside a driver call cannot be joined, so the restart itself blocks on it - stop answering the process watchdog after this many seconds so it kills and restarts the miner. That is the only thing that clears such a thread. 0 = off. CLI: --worker-kill-s
  auto-update                Signed executable update on launch: off, latest, or a GitHub version tag (e.g. v100.21). CLI: --auto-update
  dmon                       Device-monitor mode: telemetry + web UI only, no mining (CLI: --dmon)
  http_enabled               Serve the monitoring web UI + JSON API (needs the webui plugin; no plugin = no HTTP server)
  http_address               Web server bind address ("0.0.0.0" = every interface, reachable from the LAN; "127.0.0.1" keeps it on this machine). There is no authentication - anything that can reach the port can change overclocks and stop mining
  http_port                  Web server TCP port
  disable_udp                Stop this rig announcing itself on UDP 4014 and stop it listening for other bzminers. That announce is what fills the web UI's farm view - every instance on the network, their combined hashrate and power, and a link to each one's dashboard. It carries the rig name, web port, version and this rig's totals, and nothing else; turn it off on a network you do not control. CLI: --disable_udp
  proxy_bind                 Address the proxy listener (pools[].proxy_port) binds: "0.0.0.0" for every interface, or one interface's address. Rig-wide - a farm has one network. CLI: --proxy_bind
  proxy_pass                 Password every instance connecting to this proxy must present (its --pass). Empty accepts any instance that can reach the port - fine on a private LAN, not elsewhere. CLI: --proxy_pass
  save_effective             On startup, write the resolved config to config.effective.json
  oc_card_defaults           Apply bzminer's built-in, measured overclock to the few cards that have one, only when nothing (oc, oc_algos, an oc_profile or a devices[] knob) asks an overclock of that card. Today: Pearl on the RTX PRO 6000 Blackwell Workstation Edition, fan 100% with the core locked at 2700 MHz and a +1000 MHz offset. It is logged when applied and reset at exit like any startup overclock. CLI: --oc-card-defaults 0
  oc_saved                   Use the overclocks saved with 'Use from now on' on the dashboard's OC Sweep page, kept per card and algorithm in saved-overclocks.json. A saved overclock replaces the clocks, voltages and power limit set here for that card, until those settings are changed. CLI: --oc-saved 0
  bench                      Mine each algorithm's in-process bench job instead of a pool: no network, no wallet. Benches the active pools' algorithms without dialling their URLs, or xelis when no pool is active. CLI: --bench (or --test), which benches xelis unless -a names another algorithm
  benchmark                  Run a local stratum server and mine it over real TCP through each algorithm's own pool client: no pool, no wallet. Share difficulty: benchmark_diff. Benchmarks the active pools' algorithms without dialling their URLs, or xelis when no pool is active. CLI: --benchmark [difficulty], which benchmarks xelis unless -a names another algorithm
  benchmark_diff             The --benchmark share difficulty, in each algorithm's POOL units - what its pools mean by a difficulty, which is not the same work for every algorithm (each plugin's README gives its unit). 0 = none given: every algorithm serves the share target of its --bench job, so the two modes do the same work. Above 0 also turns benchmark mode on. A difficulty an algorithm's pool client cannot use is replaced by one it can (its plugin's README says which), and the log says so. Algorithms of the sha256d, cn, randomx, quantus and bramring plugins have no benchmark server: they mine their --bench job and ignore this. 0 or more. CLI: --benchmark <difficulty>
  benchmark_job_interval_ms  How long --benchmark keeps one deterministic job, in ms (1000 or more). A persistent job makes fixed-difficulty share accounting honest for memory-hard kernels. Ignored by --bench, whose job sources keep a fixed cadence of their own, and by the algorithms with no benchmark server. CLI: --benchmark-job-interval
  log_table_interval         How often the 'log' output reprints the device/pool table, in ms. Separate from --interval, which is how often the engine PUBLISHES a snapshot (the web UI and metrics want that fast). 0 = print on every snapshot. CLI: --log-table-interval
  tui_interval               How often the 'tui' dashboard redraws, in ms. A keypress redraws immediately regardless. CLI: --tui-interval
  metrics                    Columns on the MONITORING sensor table (--dmon, and the monitoring screen of the tui/log outputs). Comma- or space-separated. Takes single columns (memused, memfree, memtotal, util, memutil, core, mem, temp, memtemp, hotspot, toptemps, power, fan), sensor GROUPS that expand to everything present (temps, clocks, powers, fans, volts, currents, pcie, memory, utilization, performance, all), and any vendor metric key this rig's backends emit (pcie.tx, temp.vr_core, ...). Empty = memused,memfree,util,memutil,core,mem,temp,memtemp,hotspot. Run 'bzminer --list-columns' for every name available on THIS machine. CLI: --metrics
  device_columns             Columns on the mining screen's DEVICE table (the hardware box above the algorithm box). Same vocabulary as metrics above. Empty = memfree,memtotal,core,mem,fan,power,toptemps - toptemps is the two hottest of core/hotspot/memory on each card, each tagged with its sensor ("78C hot, 70C mem"). Run 'bzminer --list-columns' for the full list. CLI: --device-columns
  mining_columns             Columns on the MINING table (the algorithm box: shares, hashrate, pool). Its own vocabulary - id, name, cfg, shares, accepted, rejected, pending, stale, errors, eff, profit, poolhr, hr, avghr, power, temp, fan, core, mem, tbs, status, poolinfo. Empty = id,cfg,tbs,shares,eff,profit,poolhr,hr,status,poolinfo. `profit` is what a card earns a day, and is left out while that is not known. `tbs` is the MEASURED average time between shares found - what a device delivers, as opposed to the `est. tbs` its difficulty predicts. `poolinfo` is the pool's own column - height, difficulty, est. tbs and latency, one per row. Warthog leaves it out by default, because its status column carries the rig summary and wants the width; name it explicitly to get it there too. Drop it and those four pack into 'status' instead. Drop 'status' as well and the per-device status text goes with them - nothing is left wide enough to hold it. Run 'bzminer --list-columns' for the full list. CLI: --mining-columns
  cpu_metrics                Collect CPU telemetry (per-core clocks, temperatures, usage, CCD sensors). Set false on a GPU rig that does not want them, or where the reads need a privileged driver - GPU metrics are unaffected. CLI: --cpu-metrics 0
  cache_qos                  Reserve a private slice of the last-level cache for each CPU mining thread (Linux, root, and a CPU with cache allocation - AMD Zen 2 and newer, or Intel with RDT). RandomX's 2 MiB scratchpads add up to exactly the L3 on a typical rig, so left alone they evict one another; fencing them off measured +1.15% on a Threadripper PRO 9955WX (Zen 5), and -0.86% on Zen 4 - which is why it is only applied on Zen 5. Machine-wide while mining and restored on exit. CLI: --cache-qos 0
  superio_fans               Read the motherboard's sensor chip directly for fan speeds when no kernel driver publishes them (Linux, x86, and only as root). Many boards - mini-PCs especially - carry an ITE or Nuvoton chip that Linux has no driver for, and then nothing reports a CPU fan at all. Reads only, and never runs where hwmon already has fans. Set false to leave that chip alone. CLI: --superio-fans 0
  tui_width                  Console width in characters. 0 = use the terminal's own width and follow a resize, which is the default and is what you want. Set it to pin the width - for a terminal that misreports, or output being captured with no tty to ask. Pinning it LARGER than the real window makes every row wrap and the dashboard scroll, so measure before setting it. CLI: --tui-width
  tui_height                 Console height in rows. 0 = use the terminal's own height and follow a resize. Independent of tui_width: pinning one leaves the other tracking the window, and where there is no window to ask the unpinned one falls back to 80x25 rather than discarding both. CLI: --tui-height
  hashrate_window            Seconds the reported hashrate averages over. A GPU's hash counter advances one batch at a time, so an un-averaged rate reads 0, 0, 0, BURST, 0; this window is what makes it steady. Raise it for a calmer number on a bursty rig, lower it to see an intensity or thread change take effect sooner. Does not affect the 'avg' figure, which is always since start. CLI: --hashrate-window
  disable_sse                Behave as if this CPU had no SSE4.1/AES/PCLMUL, nor anything built on them. For measuring a narrower path than the hardware has - here, the portable fallback. CLI: --disable_sse
  disable_avx2               Behave as if there were no AVX/AVX2. VAES and AVX-512 go with it, since both need AVX: a CPU with AVX-512 and no AVX2 does not exist, and pretending otherwise would select a path you meant to exclude. This is the switch for measuring the AVX2 path most Zen3-and-older rigs actually run. CLI: --disable_avx2
  disable_avx512             Behave as if there were no AVX-512. AMX goes with it, riding on the same register state. CLI: --disable_avx512
  disable_vaes               Behave as if there were no VAES/VPCLMULQDQ. CLI: --disable_vaes
  disable_amx                Behave as if there were no AMX. CLI: --disable_amx
  bc250                      AMD BC-250 only; ignored on every other machine. The board ships deliberately cut down - the shader array locked to 1500 MHz, 2 of its 8 CPU cores and 16 of its 40 compute units switched off - and none of it is a fuse. `gpu` lets bzminer manage the shader clock: with `gpu_mhz` 0 the clock is left to the OS (an mmpOS/HiveOS overclock or a governor applies as set) and only a clock a previous bzminer run left forced is released; a value 500-2000 pins that clock, below stock included, with `gpu_mv` (700-1000) overriding the voltage the curve would give it. Measured on a BC-250 at 1800, warthog's janus score gains 6.8% for 10% more power, while xelis gains nothing, being bound by memory rather than compute. `cpu` enables all 8 cores and takes effect on the NEXT boot, the core mask being read when the OS enumerates CPUs. `cu` is OPT-IN: it enables all 40 compute units LIVE at startup with no reboot or driver reload - Pearl measured 2.105 -> 3.451 T MAC/s - and needs root. It is off by default because the 16 extra CUs were switched off at the factory and on some boards they are defective, faulting only under load; stress test a board before trusting it. All of it is volatile - a cold power cycle restores the factory setup. CLI: --no-bc250-gpu / --no-bc250-cpu / --bc250-cu / --bc250-gpu-clock / --bc250-gpu-mv
  disable_1gb_huge_pages     Disable 1 GB huge pages while retaining smaller huge pages
  disable_huge_pages         Allocate with ordinary pages rather than huge ones. Huge pages are meant to help - a large ring is far fewer TLB entries at 2 MB than at 4 KB - but on a working set that already fits the TLB they buy nothing while still needing privileges. This is how a rig owner finds out which case theirs is. CLI: --disable_huge_pages
  pool                       Active pool(s) from pools[]: an index (0 or "0"), an array ([0, 2] = multiple pools), or [] for monitoring mode. Omit = all pools (first primary, rest failover). CLI: --pool
  force_algo                 Override the algorithm on the configured pools, whatever wrote them. One algorithm ("warthog") sets pool 0; a list sets one pool each, in order - either JSON (["warthog", "xelis"]) or comma separated ("warthog,xelis"). It is TOP-LEVEL, not a field inside pools[], because a mining OS rewrites the pool block from its own algorithm list - so an algorithm bzminer gained after that front-end shipped cannot be selected in its UI, and an override placed inside pools[] would be overwritten by it. CLI: --force_algo
  device_select              Which GPUs mine, as a comma- or space-separated list of device numbers and/or pci ids ("0,2", "29:0", "0000:29:00"). Bare entries are an ALLOWLIST - only those cards mine - and entries prefixed '!' a DENYLIST ("!1" = every GPU but device 1). The two cannot be mixed, since "0,!1" has two readings and neither is obviously right. Empty = every GPU mines. This is the one-line form of devices[].enabled and the two are ANDed, so a card disabled in either place does not mine. GPUs only: the CPU is governed by device_types.cpu / cpu_threads. RIG-WIDE - to keep a card out of ONE algorithm of several, name it in that algorithm's pools[].devices ("!1") instead. CLI: --devices
  watchdog_restarts          How many times the watchdog restarts a crashed or hung worker before giving up. Counts only crashes that come close together: a worker that ran for 10 minutes or more resets the count, so a rig that crashes once in a while keeps being restarted. So does an OC sweep trial that finished since the last crash. 0 = never give up. CLI: --watchdog-restarts
  duplicate_devices          Additional independent mining instances per CPU/GPU (0..63). 0 means no copies; 1 means two instances. devices[].duplicates overrides this per physical device. CLI: --duplicate-devices
  intensity                  Mining intensity for every GPU that does not name its own in devices[]: how much work one launch is asked for, in units of 65536 nonces (1-4096). 0 = auto, which lets the algorithm choose. devices[].intensity is addressed by enumeration index and still wins where it is set, so this is the one to use for a whole rig. Shown as i<n> in the mining table's cfg column. CLI: --intensity
  cpu_threads                How many CPU threads mine. 0 = auto, which holds back one processor on a small machine and two above 8 threads, so the miner's own threads - and yours - are not competing with workers. A negative value leaves that many available logical processors free for other work (-4 uses 28 of 32), with at least one mining thread. Set it to the full thread count to mine on everything. Caps every CPU pool the run starts, including an algorithm's own - Pearl's share prover used to size itself from the machine and ignore this. Movable while mining with the console's [t]/[T] keys. CLI: --cpu_threads
  cpu_affinity               Which processors mine, as a list: "0-7,16,18". Takes PRECEDENCE over cpu_threads, since it names the processors outright. Everything not listed is left for the miner's management threads. CLI: --cpu_affinity
  bandwidth_test             Measure each GPU's host<->device PCIe bandwidth once at startup, for algorithms that stream results off the GPU and use it as a hard ceiling (warthog); other algorithms skip it. Costs ~1s per GPU. CLI: --bandwidth-test
  bandwidth_test_mb          Per-copy buffer size for that measurement, in MiB. Large enough to measure throughput rather than launch latency
  test_dev_fee_user_seconds  Dev-fee TEST CYCLE: mine for you this many seconds, then for the algorithm's author, and repeat. 0 = off, the normal schedule. The real one pays the fee as a time debt, so its first slice is five minutes into a run and its second an hour later - correct, and impossible to sit and watch. This makes the whole cycle visible in a minute: the switch, the dev pool's subscribe, the switch back, your own work resuming. A diagnostic, not a tuning knob - the cycle can only ever pay MORE than the declared fee, never less. CLI: --test-dev-fee <user_s>[:<dev_s>]
  test_dev_fee_dev_seconds   How long each dev leg of that cycle runs. 0 = the same as test_dev_fee_user_seconds, so a bare `--test-dev-fee 30` is 30 seconds each way. Raised automatically if the split you asked for would come to less than the declared fee
  pools[].url                Pool URL (CLI: -p / --pool / --url; stratum+ssl:// for TLS). Repeat the flag for backups - the first is the primary and the rest are rotated through on disconnection
  pools[].wallet             Payout wallet address (CLI: -w / --wallet)
  pools[].worker             Worker / rig name; sent to the pool as wallet.worker (CLI: --worker)
  pools[].pass               Password (CLI: --pass; note -p is the POOL URL, as in bzminer 1.x)
  pools[].algo               Algorithm (CLI: -a / --algo). Active pools are grouped by algorithm and every algorithm mines AT ONCE, each on its own devices: entries sharing an algorithm are one group, primary first, the rest its failovers
  pools[].ssl_verify         stratum+ssl: verify the pool's TLS certificate chain + hostname (CLI: --ssl-verify)
  pools[].user               LEGACY combined login, sent verbatim instead of wallet.worker. Only for a pool that wants something other than that shape - set wallet and worker instead (CLI: -u / --user)
  pools[].devices            WHICH devices mine this pool's algorithm when the rig runs more than one: device numbers, pci ids, '!' exclusions, and the types cpu, gpu, nvidia, amd, intel, none. Bare entries = only those ("nvidia", "0,2"), '!' entries = everything but those ("!cpu" = this algorithm stays off the CPU and the others keep it; "!1" = all but device 1), "none" = nothing on this rig (an algorithm this rig only PROXIES). This is the per-algorithm form of device_types / device_select, which are rig-wide. Empty = every device this algorithm can use. Any device mines any number of algorithms side by side (one context each, or a plugin's dual-mining route for a pair that has one), and the CPU's threads are split among them; to keep algorithms on different cards, give each its own list. Two entries of the same algorithm naming DIFFERENT devices are two groups (CLI: --devices<N>, or --cpu<N> 0 / --nvidia<N> 0 / --amd<N> 0 / --intel<N> 0 for one type)
  pools[].cpu_threads        How many of the rig's CPU threads this algorithm gets when it shares the CPU with another. 0 = an even share of the rig-wide cpu_threads budget. Placed on unused processors first; counts that add up to more than there are overlap and share (CLI: --cpu_threads<N>)
  pools[].cpu_affinity       ...or the processors this algorithm mines on, named outright ("0-7,16"). Wins over cpu_threads and is honoured exactly, overlaps included (CLI: --cpu_affinity<N>)
  pools[].proxy_port         Serve this algorithm's work to OTHER bzminer instances on this TCP port: this instance keeps the one pool connection, and every bzminer started with -p bzproxy://<this host>:<port> mines the same jobs through it. Their shares go upstream from here, and each instance is shown here as one light-blue row with its hashrate, power and devices. The port is TLS. Each rig keeps its own dev fee and pays it through a tunnel this proxy opens to the algorithm's fee pools, so the rigs need no internet of their own; this proxy signals its own slice so the farm pays in one window. A proxy may mine on its own devices as well, or on none (--devices none). 0 = off. Per algorithm, like devices (CLI: --proxy_port<N>)
  pools[].mo_algos           Algorithms THIS pool offers when algo is mo. Empty uses mo.algos above. Two mo pools are two connections in the one miner: the pool picks one algorithm per connection, so the GPUs and the CPU each get their own list and their own devices. cn is cn/gpu. Clocks for each algorithm are oc_algos.<algo> (CLI: --mo-algos<N>, --oc-algo)
  devices[].index            WITHOUT pci: the enumeration ordinal this entry configures (counts EVERY device enumerated, so disabling one does not renumber the others). WITH pci: the device NUMBER that card is given - what --devices and pools[].devices select it by, and the order the mining table lists devices in; cards not renumbered keep enumeration order and fill the numbers left over. Omitted (-1) = this entry addresses whatever pci says and nothing else, so an entry that only names a card cannot also configure device 0
  devices[].intensity        Mining intensity: how much work one GPU launch is asked for, in units of 65536 nonces (1-4096). 0 = auto, which is 64. Higher keeps the card busy longer per launch; lower picks up a new job sooner. Shown as i<n> in the mining table's cfg column
  devices[].duplicates       Additional copies of this physical device (0..63); -1 inherits duplicate_devices. Copies have separate selection IDs and mining state, sharing physical sensors and clocks
  devices[].enabled          Whether to mine on this device. To turn off a whole vendor or the CPU instead, use device_types below
  devices[].pci              WHICH card this entry is, as "domain:bus:device" - written by bzminer on first run, and the field entries are matched on. Preferred over index, which moves when a card is added or removed
  devices[].name             The card's name, written by bzminer so the file says what it means without the rig in front of you. Not read back - pci is the key
  devices[].architecture     The card's architecture ("Ampere", "RDNA3"), written by bzminer. Not read back
  devices[].pci_subsystem_id The board's PCI subsystem pair, "vendor:device" - written by bzminer. The device id alone names the CHIP, which is the same on a reference card and a partner's; this names the board. Not read back
  devices[].core_clock_offset This card's core VF-curve offset in MHz. Empty = use the global oc.core_clock_offset
  devices[].memory_clock_offset This card's memory VF-curve offset in MHz. Empty = use the global oc.memory_clock_offset
  devices[].power_limit      This card's board power cap in watts. Empty = use the global oc.power_limit. Outside the card's own range it is set to the card's minimum or maximum, and the log says which
  devices[].lock_core_clock  Pin THIS card's core clock in MHz (0 = unlock). Empty = use the global oc.lock_core_clock. A lock pins the clock where an offset shifts the curve and still lets it boost - a card can carry both
  devices[].lock_memory_clock Pin THIS card's memory clock in MHz (0 = unlock). Empty = use the global oc.lock_memory_clock. Only accepted at one of the board's own supported clocks; bzminer says which one you will get if you ask for another
  devices[].lock_core_voltage Run THIS card's locked core clock at this voltage, in mV (0 = release). Empty = use the global oc.lock_core_voltage
  devices[].core_voltage_offset THIS card's core voltage offset in mV, negative = undervolt (0 = stock); AMD, and NVIDIA through its core offset. Empty = use the global oc.core_voltage_offset
  devices[].xbar_ratio       THIS card's crossbar (XBAR) clock ratio as a fraction of the core clock, 0.1..1.2 (0 = stock); dual-rail NVIDIA cards only. Empty = use the global oc.xbar_ratio
  devices[].xbar_min_voltage THIS card's crossbar/MSVDD minimum voltage floor in mV (0 = stock); dual-rail NVIDIA cards only. Empty = use the global oc.xbar_min_voltage
  devices[].fan_speed        This card's fan: a fixed duty ("70") or a temperature curve, same syntax as oc.fan_speed. Empty = use the global one
  devices[].oc_profile       Named oc_profiles entry for this card. Includes its base oc and oc_algos settings, in both switching and fixed mining. Explicit card knobs win. CLI: --oc-profile <device>=<name>
  device_types.nvidia        Mine on NVIDIA devices. RIG-WIDE: false keeps them out of EVERY algorithm the rig mines; to keep them out of one algorithm of several, put "!nvidia" in that algorithm's pools[].devices (CLI: --nvidia, or --nvidia2 0 for algorithm 2 alone)
  device_types.amd           Mine on AMD devices. Rig-wide, as above: "!amd" in pools[].devices is the per-algorithm form (CLI: --amd, or --amd2 0)
  device_types.intel         Mine on Intel devices. Rig-wide, as above: "!intel" in pools[].devices is the per-algorithm form (CLI: --intel, or --intel2 0)
  device_types.igpu          Mine on integrated GPUs (a CPU's built-in graphics). A filter across the vendors, not a vendor: false keeps every integrated GPU out and leaves the discrete cards alone; "!igpu" in pools[].devices is the per-algorithm form (CLI: --igpu 0, --igpu2 0, or --devices !igpu). Naming it on the command line (--igpu) mines on the integrated GPUs only
  device_types.igpu_named    Written by the command line's bare --igpu: integrated GPUs mine whatever their vendor flag says. Leave it alone in a config file unless you mean it
  device_types.cpu           Mine on the CPU. RIG-WIDE: false takes the CPU away from EVERY algorithm. A rig mining two algorithms that wants the CPU on only one of them leaves this true and puts "!cpu" in the OTHER algorithm's pools[].devices (CLI: --cpu, or --cpu2 0 for algorithm 2 alone)
  oc.power_limit             Board power cap in watts. One value for every card, or a per-device list ("160,180"). A value outside a card's own range is set to that card's minimum or maximum rather than ignored, and the log says so. NVIDIA only. Like every setting in this block it needs bzminer running as administrator (Windows) or root (Linux); without that each one is refused, with a warning (CLI: --oc-power-limit)
  oc.core_clock_offset       Core VF-curve offset in MHz (CLI: --oc-core-clock-offset)
  oc.memory_clock_offset     Memory VF-curve offset in MHz (CLI: --oc-memory-clock-offset)
  oc.lock_core_clock         Pin the core clock in MHz instead of letting boost wander; 0 = unlock (CLI: --oc-lock-core-clock)
  oc.lock_memory_clock       Pin the memory clock in MHz; 0 = unlock (CLI: --oc-lock-memory-clock)
  oc.lock_core_voltage       Run the LOCKED core clock at this voltage, in mV - what Afterburner calls locking a voltage to a frequency, and an undervolt when the voltage is below what the card would use. Needs lock_core_clock, and replaces core_clock_offset: bzminer reads the card's voltage/frequency curve and sets the offset that puts this voltage at the locked clock, then says which voltage it landed on (the curve moves in steps, so it can be one step off). 0 = release. NVIDIA (Windows and Linux): by moving the core offset, bounded by the card's own minimum and maximum voltage, and HELD there - the curve shifts as the card warms, so bzminer re-checks it every 5 s and moves the offset back; a card with no core offset (CMP 170HX) cannot take it. Intel Arc: by rewriting the card's voltage curve (the whole curve moves so the locked clock lands on this voltage, within -150..+60 mV of the card's own), which Intel refuses until YOU accept its overclock waiver - set accept_intel_waiver. Console: oc clock=2400 voltage=800 (CLI: --oc-lock-core-voltage)
  oc.core_voltage_offset     AMD (RDNA2 and newer): offset the WHOLE core voltage/frequency curve by this many mV, negative = undervolt - AMD's voltage offset, the one LACT and Adrenalin set. Needs no clock lock: the card keeps boosting, at less voltage for every clock. Clamped to the card's own range (RDNA3 -450..0, RDNA4 -200..0) and never above 0. NVIDIA (-250..0): its driver has no such setting, so bzminer reads the card's curve and sets the core offset that undervolts by at most this many mV anywhere in the card's voltage range - about that much at the top, less lower down where the curve is steeper - and says how much typically; it replaces core_clock_offset. One value or a per-device list (CLI: --oc-core-voltage-offset)
  oc.xbar_ratio              Dual-rail NVIDIA cards (RTX 3080/3090, 5070 Ti/5080/5090): run the crossbar (XBAR) clock at this fraction of the core clock, 0.1..1.2, e.g. "0.6" (0 = restore stock). One value or a per-device list (CLI: --oc-xbar-ratio)
  oc.xbar_min_voltage        Dual-rail NVIDIA cards: lower the crossbar/MSVDD minimum voltage floor to this many mV, e.g. "675" (0 = restore stock); pair with xbar_ratio. One value or a per-device list (CLI: --oc-xbar-min-voltage)
  oc.fan_speed               Fixed duty ("60") or a temperature curve: t:<target>[<min>-<max>] for CORE temp, th:... for HOTSPOT, tm:... for MEMORY, e.g. "t:60[25-75] tm:80[50-100]". With several clauses the one demanding the most cooling wins. The fan moves about a point per second toward the target, so it settles instead of hunting; add a:<1-10> to set how hard it chases (see fan_aggressiveness). NVIDIA and AMD; an Intel card reports its fan but exposes no way to drive it (CLI: --oc-fan-speed)
  oc.fan_aggressiveness      How hard a fan curve chases its target, 1 (gentle: slow and quiet, about a third of the default rate) to 10 (aggressive: about four times it, for a card that runs close to its limit). 0 = the default, 5: about a point of fan per degree off target per second, at most two points a second. A curve's own a:<n> wins over this; no effect on a fixed duty. Live: the dashboard's Tune panel and the console (oc 0 fan=t:60[25-75],a:8) (CLI: --oc-fan-aggressiveness)
  oc.delay_ms                Apply the whole startup overclock this many milliseconds AFTER the pool connects, instead of at startup. A card clocked before it has a job can crash on its first launch, and a rig that never reaches its pool is never clocked. Mining only - monitoring mode has no pool and applies immediately. 0 = at startup (CLI: --oc-delay-ms)
  oc.reset                   null = on an algorithm switch, reset a card this run overclocked (a card with no OC asked of it is never touched); false = preserve external OC; true = reset before applying OC (CLI: --oc-reset [true|false])
  oc.accept_intel_waiver     Intel Arc: accept Intel's overclock waiver, which Intel requires before any VOLTAGE change (lock_core_voltage). Intel records that YOU accept a shorter life for the card; bzminer never accepts it for you, and without this the voltage knob stays refused (CLI: --oc-accept-intel-waiver)
  oc.power_tuner             NVIDIA: undervolt each mining card at its locked core clock (lock_core_clock is required), giving up at most power_tuner_loss percent of its rate for power. bzminer measures the starting point, raises the core offset a VF step at a time until the card faults or slows, then lowers the lock while the rate stays within the budget, and keeps the best TH/W point one step clear of any fault. Faults restart the worker and tuning resumes; expect 15-30 minutes per card, best done one card at a time. The result is saved per card, algorithm and starting overclock in power-tuner.json and reused on later starts; a fault in service moves it down a step (CLI: --oc-power-tuner)
  oc.power_tuner_loss        Most rate the power tuner may give up, in percent of the starting point, 0.1-25 (CLI: --oc-power-tuner-loss)
  oc.power_tuner_reset       Forget the saved power tuner result for the current setup and tune again (CLI: --oc-power-tuner-reset)
  sweep.enabled              Test overclocks on one GPU and one algorithm. Supply -p on the command line to mine live. Otherwise use a local benchmark. Explicit OC settings stay fixed (--oc-sweep)
  sweep.apply                Keep mining on the live pool with the selected overclock (--oc-sweep-apply)
  sweep.price_check          Minutes between price checks once mining continues with a sweep's overclock: the coin's price, difficulty and block reward are looked up again, and the card moves to another overclock the sweep confirmed if that now earns more. 0 turns it off, otherwise 5..10080. Needs sweep.coin and a profit or balanced target (--oc-sweep-price-check)
  sweep.use                  Mine with the winner of a saved sweep instead of sweeping: latest takes each card's newest finished sweep for its algorithm from sweep.output, identical does too and gives a card without one the newest sweep of a card of the same model, or name one sweep.json (--oc-sweep-use)
  sweep.fresh                Start a new sweep instead of continuing one that an earlier launch left unfinished (--oc-sweep-new)
  sweep.retry_unstable       Try overclocks again that crashed this card in an earlier sweep (--oc-sweep-retry-unstable)
  sweep.auto_reboot          For a sweep nobody watches: start this command again when the PC boots until the sweep ends, and restart the PC when a trial costs it the card, at most five times. Needs root on Linux (systemd) or an administrator on Windows, where it starts once the user has signed in (--oc-sweep-reboot)
  sweep.boot                 Set by bzminer on the launch that sweep.auto_reboot makes
  sweep.own_price            Set by bzminer: coin_price was typed, so a price check leaves it alone
  sweep.own_yield            Set by bzminer: coins_per_th was typed, so a price check leaves it alone
  sweep.seconds              Length of one OC trial in seconds, warmup included, 10..3600 (--oc-sweep-seconds)
  sweep.max_temp             GPU temperature limit in C, 40..95 (--oc-sweep-max-temp)
  sweep.max_power            Power limit in watts, 0 for automatic, up to 5000 (--oc-sweep-max-power)
  sweep.min_power            Lowest power limit to try in watts, 0 for automatic (half the highest) (--oc-sweep-limit-power <min>:<max> sets this and max_power)
  sweep.limits               Ranges the sweep stays inside, e.g. {"core_clock":{"min":1200,"max":1800},"core_voltage":{"min":750,"max":850}}. Knobs: core_clock, memory_clock, core_offset, memory_offset (MHz), core_voltage, voltage_offset, xbar_min_voltage (mV), xbar_ratio. Core clock, memory clock and core offset are searched anyway; the others are only searched when they have a range. On AMD the clocks are the card's highest clocks (--oc-sweep-limit-core-clock 1200:1800 and so on)
  sweep.mode                 Choose quick, normal or exhaustive (--oc-sweep-mode)
  sweep.target               Choose auto, efficiency, hashrate, profit or balanced. Auto uses profit when prices are supplied and efficiency otherwise (--oc-sweep-target)
  sweep.output               Directory for reports and measurements (--oc-sweep-output)
  sweep.recalculate          Recalculate a saved sweep.json without mining. Omitted economics keep their recorded values (--oc-sweep-recalculate)
  sweep.coin                 Look up this coin's price and daily yield before the sweep, e.g. prl. coin_price and coins_per_th override it. Needs electricity (--oc-sweep-coin, coins: --list-coins)
  sweep.currency             Three-letter currency for the coin price lookup. Give electricity in the same one (--oc-sweep-currency)
  sweep.electricity          Electricity cost per kWh below 1e20, 0 for free, -1 for unspecified (--electricity-cost)
  sweep.revenue              Gross daily revenue per TH/s below 1e50 in the same currency as electricity, -1 for unspecified (--revenue-per-th)
  sweep.coin_price           Price per coin, used with coins_per_th in place of revenue, -1 for unspecified (--coin-price)
  sweep.coins_per_th         Gross daily coins per TH/s, -1 for unspecified (--coins-per-th)
  sweep.pool_fee             Pool fee percent from 0 to below 100, -1 for unspecified (--pool-fee)
  sweep.psu_efficiency       Power supply efficiency percent from 0.01 to 100, -1 for unspecified (--psu-efficiency)
  earnings.interval          Minutes between lookups of the mined coin's price, difficulty and block reward for the profit/day figures, 30..10080. 0 = never look anything up (--earnings-interval)
  earnings.coin              The coin you mine when several share its algorithm, e.g. rvn for kawpow. Comma-separated for more than one algorithm (--earnings-coin, coins: --list-coins). The electricity price, currency and fees are sweep.electricity, sweep.currency, sweep.pool_fee and sweep.psu_efficiency
  utilities.startup          Allowlisted utility IDs to complete before mining starts; any failure stops startup. CLI: --startup-utility ID (repeatable). List IDs with --list-utilities; run once with --utility ID. Empty by default.
  mo.algos                   Algorithms a MoneroOcean connection offers when that pool leaves mo_algos empty. Comma-separated registry names. Empty offers kawpow, ergo, etchash, cn/gpu, pearl and c29. randomx is not in that list; a pool that should mine it names randomx in its own mo_algos. A password of worker~algo is a pin and is removed, because a pin disables switching (CLI: --mo-algos)
  mo.cache                   Where measured hashrates are kept, per PCI id per algorithm, so the next start can log in without measuring again (CLI: --mo-cache)
  mo.benchmark_seconds       How long to hash each uncached algorithm before the login. The wait for the first hash is extra, up to three minutes. 0 uses the cache only and skips anything it does not cover (CLI: --mo-benchmark-seconds)
  mo.min_time_seconds        algo-min-time sent to the pool: how long it should stay on an algorithm before picking another. The miner switches when the job's algorithm changes (CLI: --mo-min-time)
  mo.rebenchmark             Ignore the cache and measure every offered algorithm this start (CLI: --mo-rebenchmark)
  mo.dual_top                Opt-in measured dual switching: 0 disables; 2..6 shortlists the most profitable solo algorithms and tests each unordered pair. Fresh solo/pair calibration is required every start. GPU-only connections with matching device rosters. CLI: --mo-dual [2..6] (bare means 2)
  mo.dual_seconds            Measured seconds per solo or pair after algorithm-specific warmup (30..3600). Each pair also runs solo controls before and after. CLI: --set mo.dual_seconds=30
  mo.profit_url              MoneroOcean public pool_statistics profitability endpoint; quotes rank expected payout after existing fees, before electricity costs
  mo.profit_refresh_seconds  Profitability refresh interval (10..3600 seconds)
  mo.profit_max_age_seconds  Maximum quote age, from refresh interval through 86400 seconds. Stale quotes disable pairs and select measured solo operation
  mo.dual_gain_percent       Minimum expected payout improvement (0..100 percent) before entering a pair or switching modes. min_time_seconds also controls local residence time
  mo.dual_report             JSON benchmark report with concurrent rates, solo controls, clock owner and OC signature. Report is never reused as fresh calibration. Empty disables writing

Examples:
  bzminer -p stratum+tcp://pool:3333 -w <wallet> --worker rig --pass x -a sha256d
  bzminer -a warthog -w <wallet>.rig -p stratum+tcp://pool:3001 --nvidia
          --oc-power-limit 160 --oc-fan-speed "t:60[25-75] tm:80[50-100]"
  bzminer --pool 1                (mine only pools[1] from config.txt)
  bzminer --dmon                  (device-monitor mode: metrics + web UI, no mining)
  bzminer --oc-reset              (undo overclock settings a killed run left behind)
  bzminer -a pearl --devices 23:0 --oc-sweep --oc-lock-memory-clock 810 --oc-sweep-seconds 60
          --oc-sweep-coin prl --electricity-cost 0.10
  bzminer --set http_address=0.0.0.0 --set http_port=8080

Runtime options:
  Use --backends.<key>, --pearl.<key> or --quantus.<key>, or the matching
  objects in config.txt. Legacy AMD GPUs need no opt-in.
  Remaining experimental controls are documented in docs/env-vars.txt.
```

## Every setting

`config.txt` is JSON, and every field is optional — what follows is the complete
set with its defaults, straight out of `bzminer --config-doc`. Any of them can
also be set on the command line with `--set <path>=<value>`.

The shipped `config.txt` is this file, so you can edit it in place. It starts in
**monitoring mode** (`"pool": []`) — sensors and the dashboard, no mining — so a
fresh install does not start hashing to a placeholder wallet. Put your wallet in
`pools[]` and set `"pool": 0` to mine.

```jsonc
// bzminer configuration (config.txt), JSON. Every field is optional; the
// values below are the defaults. Override any of them on the command line
// with:  --set <path>=<value>
{
  // Default named OC preset. CLI: --oc-profile NAME; per-card selection: --oc-profile PCI=NAME. Both fixed mining and profit switching use it
  "oc_profile": "",
  // Reusable presets: {"eco":{"oc":{"power_limit":"200"},"oc_algos":{"pearl":{"lock_memory_clock":"810"}}}}. Selected preset fields override global oc/oc_algos; explicit devices[] knobs win
  "oc_profiles": {},
  // Per-algorithm OC defaults, also used outside profit switching. Example: {"pearl":{"power_limit":"200"}}. CLI: --oc-algo pearl power=200
  "oc_algos": {},
  "log": {
    // Log verbosity: network, debug, info, warn, or error (network = the exact pool/stratum wire messages). `trace` is developer detail and is reached only with --internal-log; a config that still says trace is read as network
    "level": "info",
    // Write the log to this file instead of bzminer.worker.log. There is always a file log; this only changes its name/path
    "file": "",
    // Verbosity of the LOG FILE, when it should differ from the console. Same names as `level`. Empty = follow `level`, INCLUDING live changes from the [+/-] keys. Set this to pin the file: e.g. file_level debug with level info keeps the screen readable while still capturing a file worth sending to support (CLI: --logfile-level)
    "file_level": "",
    // What to do with an existing log file: append (default - what bzminer has always done), overwrite (truncate, so the file is only this run), or timestamp (leave it and open bzminer.worker.<date>_<time>.log, keeping every run). A watchdog RESTART never truncates - it would delete the crash that caused it - so overwrite appends from the second worker onwards. CLI: --logfile-mode
    "file_mode": "append",
    // Write the MONITOR screen's sensor table to this file, one block per sample. Only while that screen is being viewed - on any other output there is nothing of its to record. Empty (default) = no monitor log. CLI: --monitor-logfile
    "monitor_file": "",
    // The same three choices as `file_mode`, for the monitor log. Separate so a rolling appended miner log can sit beside a timestamped file per monitoring session. CLI: --monitor-logfile-mode
    "monitor_file_mode": "append",
    // Longest single field kept in a `network`-level wire log line, in characters. Anything longer becomes "<elided, N chars>" and runs of unprintable bytes become "<binary, N bytes>" - the rest of the frame is logged exactly as it went over the wire, so a Pearl share's ~140 KB proof no longer buries the frames either side of it. 0 prints raw frames with nothing removed. CLI: --log-wire-max
    "wire_max": 256
  },
  "network": {
    // Pool / network socket timeout, in milliseconds
    "timeout_ms": 30000,
    // Delay before reconnecting after a disconnect, in milliseconds
    "reconnect_ms": 5000,
    // Seconds between primary-pool probes while using a fallback pool; values below 5 use 300
    "primary_probe_s": 300,
    // Route all pool connections through a SOCKS5 proxy: socks5://[user:pass@]host:port (empty = direct). CLI: --proxy
    "proxy": ""
  },
  "plugins": {
    // Auto-download/update plugins from the manifest: auto|on|off (auto = on for the lite build, off for the full build). CLI: --plugin-update
    "update": "auto",
    // Override the plugin manifest URL (empty = built-in GitHub default + bzminer.com fallback). CLI: --plugin-manifest
    "manifest_url": ""
  },
  "backends": {
    // Enable the CPU compute backend
    "cpu": true,
    // Enable the CUDA compute backend
    "cuda": true,
    // Enable the OpenCL compute backend, including legacy AMD GPUs with compatible kernels
    "opencl": true,
    // Enable the Metal compute backend
    "metal": true,
    // Expose OpenCL devices normally owned by CUDA or Metal; disable the other backend to avoid mining a GPU twice
    "opencl_include_owned_devices": false
  },
  "pearl": {
    // Pearl V3 on supported CUDA cards. The default k3 uses CPU planning. Choose x8 to skip K3 planning and reduce CPU use. Set with --pearl-mode
    "mode": "k3",
    // Number of B slabs per K3 attempt. Use 0 for automatic selection or 1..16 to reuse each plan across that many slabs. Larger values use more GPU memory. Set with --pearl-k3-bmult
    "k3_bmult": 0,
    // Experimental signed search for the 40 GiB CMP 170HX in k3 mode. Use 1 to enable. Set with --pearl-cmp-k3
    "cmp_k3": 0
  },
  "quantus": {
    // CUDA hashes per launch; null selects the device default
    "cuda_batch": null,
    // CUDA block size; null selects the kernel default
    "cuda_block": null,
    // Custom CUDA kernel layout (0 generic, 1 affine, 2 prepared affine); use null for bundled images
    "cuda_affine": null,
    // Custom OpenCL kernel layout (0 generic, 1 affine, 2 prepared affine); use null for bundled images
    "opencl_affine": null,
    // CUDA double buffering; null selects the qualified RTX 4090 default
    "double_buffer": null,
    // CUDA speculative cancellation; null selects the qualified RTX 4090 default
    "cancel_speculative": null,
    // CUDA current-work cancellation; null selects the qualified RTX 4090 default
    "cancel_current": null,
    // QUIC authentication token file; takes precedence over auth_token
    "auth_token_file": "",
    // QUIC authentication token; empty uses the configured wallet
    "auth_token": "",
    // QUIC server certificate SHA-256 pin file; takes precedence over tls_pin
    "tls_pin_file": "",
    // QUIC server certificate SHA-256 pin in hex
    "tls_pin": ""
  },
  "safety": {
    // Pause a GPU (mining stops on that card only, auto-resumes when it cools) when its core or hotspot temp exceeds this, in C. 0 = off
    "max_temp_c": 0,
    // Pause a GPU when its board power exceeds this, in W. 0 = off
    "max_power_w": 0,
    // Pause a GPU when its 12VHPWR CONNECTOR current (aggregate of all pins, not per-pin) exceeds this, in A. NVIDIA Blackwell on Windows only. 0 = off
    "max_current_a": 0,
    // Pause a GPU when its WORST SINGLE 12VHPWR pin exceeds this, in A - the connector failure mode the aggregate cannot see. Needs per-pin shunts: ASUS ROG Astral RTX 5080/5090 on Windows only. 0 = off
    "max_pin_current_a": 0,
    // Pause a GPU when the difference between its highest- and lowest-current 12VHPWR pins exceeds this, in A. ASUS ROG Astral RTX 5080/5090 on Windows only. GPUProbe's sample alarm uses 5.5 A. 0 = off
    "max_pin_imbalance_a": 0,
    // How long a card must stay over a limit before it is paused, in seconds (rejects transient spikes)
    "sustain_s": 15,
    // Resume only once the value drops to (limit - this), in the tripped limit's unit (C/W/A) - hysteresis so it does not flap
    "resume_margin": 5,
    // And stayed under the resume point this long, in seconds
    "resume_s": 5
  },
  "stall_guard": {
    // Restart mining (device implementations rebuilt, pools reconnected) when the rig is connected and reporting a hashrate but the pool credits no shares, or a card stops adding hashes (worker_hang_s). false = off: mining is never restarted for a stall. Every restart line names the setting that caused it. CLI: --stall-guard on|off
    "enabled": true,
    // Never act before this long without an accepted share, in seconds - the floor under gap_multiple. CLI: --stall-min-idle-s
    "min_idle_s": 900,
    // Nor before this many times how long a share SHOULD take here - the measured mean interval between this algorithm's shares, or what the difficulty predicts (the est. tbs under the table) until two shares exist to measure one - whichever wait is longer. Shares are Poisson-distributed, so a genuine gap this long has probability e^-20. Lower it to detect a stall sooner on a rig whose shares are hours apart, at the cost of restarting a merely unlucky one. CLI: --stall-gap-multiple
    "gap_multiple": 20,
    // Minimum seconds between two recoveries
    "cooldown_s": 1800,
    // Give up after this many recoveries in a row that produced no accepted share - a restart loop mines less than a stall. 0 = never give up
    "max_ineffective": 3,
    // The OTHER signal: a device thread that has stopped hashing at all (no completed batch, so not one hash added) while the rig is mining and that card is not parked. Try a restart after this many seconds. Must clear the longest legitimate silence a device can have, which is a BUILD - a DAG, a kernel load, a PCIe probe - not a search. Counts HASHES, not shares: a healthy card adds some every batch at any pool difficulty, so unlike the share rule this window does not grow with the expected share time. When the power tuner is running, the point in force when the card stopped is counted as a fault. 0 = off. CLI: --worker-hang-s
    "worker_hang_s": 300,
    // And if that did not help, or did not finish - a thread wedged inside a driver call cannot be joined, so the restart itself blocks on it - stop answering the process watchdog after this many seconds so it kills and restarts the miner. That is the only thing that clears such a thread. 0 = off. CLI: --worker-kill-s
    "worker_kill_s": 900
  },
  // Signed executable update on launch: off, latest, or a GitHub version tag (e.g. v100.21). CLI: --auto-update
  "auto-update": "off",
  // Device-monitor mode: telemetry + web UI only, no mining (CLI: --dmon)
  "dmon": false,
  // Serve the monitoring web UI + JSON API (needs the webui plugin; no plugin = no HTTP server)
  "http_enabled": true,
  // Web server bind address ("0.0.0.0" = every interface, reachable from the LAN; "127.0.0.1" keeps it on this machine). There is no authentication - anything that can reach the port can change overclocks and stop mining
  "http_address": "0.0.0.0",
  // Web server TCP port
  "http_port": 4014,
  // Stop this rig announcing itself on UDP 4014 and stop it listening for other bzminers. That announce is what fills the web UI's farm view - every instance on the network, their combined hashrate and power, and a link to each one's dashboard. It carries the rig name, web port, version and this rig's totals, and nothing else; turn it off on a network you do not control. CLI: --disable_udp
  "disable_udp": false,
  // Address the proxy listener (pools[].proxy_port) binds: "0.0.0.0" for every interface, or one interface's address. Rig-wide - a farm has one network. CLI: --proxy_bind
  "proxy_bind": "0.0.0.0",
  // Password every instance connecting to this proxy must present (its --pass). Empty accepts any instance that can reach the port - fine on a private LAN, not elsewhere. CLI: --proxy_pass
  "proxy_pass": "",
  // On startup, write the resolved config to config.effective.json
  "save_effective": false,
  // Apply bzminer's built-in, measured overclock to the few cards that have one, only when nothing (oc, oc_algos, an oc_profile or a devices[] knob) asks an overclock of that card. Today: Pearl on the RTX PRO 6000 Blackwell Workstation Edition, fan 100% with the core locked at 2700 MHz and a +1000 MHz offset. It is logged when applied and reset at exit like any startup overclock. CLI: --oc-card-defaults 0
  "oc_card_defaults": true,
  // Use the overclocks saved with 'Use from now on' on the dashboard's OC Sweep page, kept per card and algorithm in saved-overclocks.json. A saved overclock replaces the clocks, voltages and power limit set here for that card, until those settings are changed. CLI: --oc-saved 0
  "oc_saved": true,
  // Mine each algorithm's in-process bench job instead of a pool: no network, no wallet. Benches the active pools' algorithms without dialling their URLs, or xelis when no pool is active. CLI: --bench (or --test), which benches xelis unless -a names another algorithm
  "bench": false,
  // Run a local stratum server and mine it over real TCP through each algorithm's own pool client: no pool, no wallet. Share difficulty: benchmark_diff. Benchmarks the active pools' algorithms without dialling their URLs, or xelis when no pool is active. CLI: --benchmark [difficulty], which benchmarks xelis unless -a names another algorithm
  "benchmark": false,
  // The --benchmark share difficulty, in each algorithm's POOL units - what its pools mean by a difficulty, which is not the same work for every algorithm (each plugin's README gives its unit). 0 = none given: every algorithm serves the share target of its --bench job, so the two modes do the same work. Above 0 also turns benchmark mode on. A difficulty an algorithm's pool client cannot use is replaced by one it can (its plugin's README says which), and the log says so. Algorithms of the sha256d, cn, randomx, quantus and bramring plugins have no benchmark server: they mine their --bench job and ignore this. 0 or more. CLI: --benchmark <difficulty>
  "benchmark_diff": 0,
  // How long --benchmark keeps one deterministic job, in ms (1000 or more). A persistent job makes fixed-difficulty share accounting honest for memory-hard kernels. Ignored by --bench, whose job sources keep a fixed cadence of their own, and by the algorithms with no benchmark server. CLI: --benchmark-job-interval
  "benchmark_job_interval_ms": 600000,
  // How often the 'log' output reprints the device/pool table, in ms. Separate from --interval, which is how often the engine PUBLISHES a snapshot (the web UI and metrics want that fast). 0 = print on every snapshot. CLI: --log-table-interval
  "log_table_interval": 30000,
  // How often the 'tui' dashboard redraws, in ms. A keypress redraws immediately regardless. CLI: --tui-interval
  "tui_interval": 400,
  // Columns on the MONITORING sensor table (--dmon, and the monitoring screen of the tui/log outputs). Comma- or space-separated. Takes single columns (memused, memfree, memtotal, util, memutil, core, mem, temp, memtemp, hotspot, toptemps, power, fan), sensor GROUPS that expand to everything present (temps, clocks, powers, fans, volts, currents, pcie, memory, utilization, performance, all), and any vendor metric key this rig's backends emit (pcie.tx, temp.vr_core, ...). Empty = memused,memfree,util,memutil,core,mem,temp,memtemp,hotspot. Run 'bzminer --list-columns' for every name available on THIS machine. CLI: --metrics
  "metrics": "",
  // Columns on the mining screen's DEVICE table (the hardware box above the algorithm box). Same vocabulary as metrics above. Empty = memfree,memtotal,core,mem,fan,power,toptemps - toptemps is the two hottest of core/hotspot/memory on each card, each tagged with its sensor ("78C hot, 70C mem"). Run 'bzminer --list-columns' for the full list. CLI: --device-columns
  "device_columns": "",
  // Columns on the MINING table (the algorithm box: shares, hashrate, pool). Its own vocabulary - id, name, cfg, shares, accepted, rejected, pending, stale, errors, eff, profit, poolhr, hr, avghr, power, temp, fan, core, mem, tbs, status, poolinfo. Empty = id,cfg,tbs,shares,eff,profit,poolhr,hr,status,poolinfo. `profit` is what a card earns a day, and is left out while that is not known. `tbs` is the MEASURED average time between shares found - what a device delivers, as opposed to the `est. tbs` its difficulty predicts. `poolinfo` is the pool's own column - height, difficulty, est. tbs and latency, one per row. Warthog leaves it out by default, because its status column carries the rig summary and wants the width; name it explicitly to get it there too. Drop it and those four pack into 'status' instead. Drop 'status' as well and the per-device status text goes with them - nothing is left wide enough to hold it. Run 'bzminer --list-columns' for the full list. CLI: --mining-columns
  "mining_columns": "",
  // Collect CPU telemetry (per-core clocks, temperatures, usage, CCD sensors). Set false on a GPU rig that does not want them, or where the reads need a privileged driver - GPU metrics are unaffected. CLI: --cpu-metrics 0
  "cpu_metrics": true,
  // Reserve a private slice of the last-level cache for each CPU mining thread (Linux, root, and a CPU with cache allocation - AMD Zen 2 and newer, or Intel with RDT). RandomX's 2 MiB scratchpads add up to exactly the L3 on a typical rig, so left alone they evict one another; fencing them off measured +1.15% on a Threadripper PRO 9955WX (Zen 5), and -0.86% on Zen 4 - which is why it is only applied on Zen 5. Machine-wide while mining and restored on exit. CLI: --cache-qos 0
  "cache_qos": true,
  // Read the motherboard's sensor chip directly for fan speeds when no kernel driver publishes them (Linux, x86, and only as root). Many boards - mini-PCs especially - carry an ITE or Nuvoton chip that Linux has no driver for, and then nothing reports a CPU fan at all. Reads only, and never runs where hwmon already has fans. Set false to leave that chip alone. CLI: --superio-fans 0
  "superio_fans": true,
  // Console width in characters. 0 = use the terminal's own width and follow a resize, which is the default and is what you want. Set it to pin the width - for a terminal that misreports, or output being captured with no tty to ask. Pinning it LARGER than the real window makes every row wrap and the dashboard scroll, so measure before setting it. CLI: --tui-width
  "tui_width": 0,
  // Console height in rows. 0 = use the terminal's own height and follow a resize. Independent of tui_width: pinning one leaves the other tracking the window, and where there is no window to ask the unpinned one falls back to 80x25 rather than discarding both. CLI: --tui-height
  "tui_height": 0,
  // Seconds the reported hashrate averages over. A GPU's hash counter advances one batch at a time, so an un-averaged rate reads 0, 0, 0, BURST, 0; this window is what makes it steady. Raise it for a calmer number on a bursty rig, lower it to see an intensity or thread change take effect sooner. Does not affect the 'avg' figure, which is always since start. CLI: --hashrate-window
  "hashrate_window": 30,
  // Behave as if this CPU had no SSE4.1/AES/PCLMUL, nor anything built on them. For measuring a narrower path than the hardware has - here, the portable fallback. CLI: --disable_sse
  "disable_sse": false,
  // Behave as if there were no AVX/AVX2. VAES and AVX-512 go with it, since both need AVX: a CPU with AVX-512 and no AVX2 does not exist, and pretending otherwise would select a path you meant to exclude. This is the switch for measuring the AVX2 path most Zen3-and-older rigs actually run. CLI: --disable_avx2
  "disable_avx2": false,
  // Behave as if there were no AVX-512. AMX goes with it, riding on the same register state. CLI: --disable_avx512
  "disable_avx512": false,
  // Behave as if there were no VAES/VPCLMULQDQ. CLI: --disable_vaes
  "disable_vaes": false,
  // Behave as if there were no AMX. CLI: --disable_amx
  "disable_amx": false,
  // AMD BC-250 only; ignored on every other machine. The board ships deliberately cut down - the shader array locked to 1500 MHz, 2 of its 8 CPU cores and 16 of its 40 compute units switched off - and none of it is a fuse. `gpu` lets bzminer manage the shader clock: with `gpu_mhz` 0 the clock is left to the OS (an mmpOS/HiveOS overclock or a governor applies as set) and only a clock a previous bzminer run left forced is released; a value 500-2000 pins that clock, below stock included, with `gpu_mv` (700-1000) overriding the voltage the curve would give it. Measured on a BC-250 at 1800, warthog's janus score gains 6.8% for 10% more power, while xelis gains nothing, being bound by memory rather than compute. `cpu` enables all 8 cores and takes effect on the NEXT boot, the core mask being read when the OS enumerates CPUs. `cu` is OPT-IN: it enables all 40 compute units LIVE at startup with no reboot or driver reload - Pearl measured 2.105 -> 3.451 T MAC/s - and needs root. It is off by default because the 16 extra CUs were switched off at the factory and on some boards they are defective, faulting only under load; stress test a board before trusting it. All of it is volatile - a cold power cycle restores the factory setup. CLI: --no-bc250-gpu / --no-bc250-cpu / --bc250-cu / --bc250-gpu-clock / --bc250-gpu-mv
  "bc250": {"gpu": true, "cpu": true, "cu": false, "gpu_mhz": 0, "gpu_mv": 0},
  // Disable 1 GB huge pages while retaining smaller huge pages
  "disable_1gb_huge_pages": false,
  // Allocate with ordinary pages rather than huge ones. Huge pages are meant to help - a large ring is far fewer TLB entries at 2 MB than at 4 KB - but on a working set that already fits the TLB they buy nothing while still needing privileges. This is how a rig owner finds out which case theirs is. CLI: --disable_huge_pages
  "disable_huge_pages": false,
  // Active pool(s) from pools[]: an index (0 or "0"), an array ([0, 2] = multiple pools), or [] for monitoring mode. Omit = all pools (first primary, rest failover). CLI: --pool
  "pool": [],
  // Override the algorithm on the configured pools, whatever wrote them. One algorithm ("warthog") sets pool 0; a list sets one pool each, in order - either JSON (["warthog", "xelis"]) or comma separated ("warthog,xelis"). It is TOP-LEVEL, not a field inside pools[], because a mining OS rewrites the pool block from its own algorithm list - so an algorithm bzminer gained after that front-end shipped cannot be selected in its UI, and an override placed inside pools[] would be overwritten by it. CLI: --force_algo
  "force_algo": "",
  // Which GPUs mine, as a comma- or space-separated list of device numbers and/or pci ids ("0,2", "29:0", "0000:29:00"). Bare entries are an ALLOWLIST - only those cards mine - and entries prefixed '!' a DENYLIST ("!1" = every GPU but device 1). The two cannot be mixed, since "0,!1" has two readings and neither is obviously right. Empty = every GPU mines. This is the one-line form of devices[].enabled and the two are ANDed, so a card disabled in either place does not mine. GPUs only: the CPU is governed by device_types.cpu / cpu_threads. RIG-WIDE - to keep a card out of ONE algorithm of several, name it in that algorithm's pools[].devices ("!1") instead. CLI: --devices
  "device_select": "",
  // How many times the watchdog restarts a crashed or hung worker before giving up. Counts only crashes that come close together: a worker that ran for 10 minutes or more resets the count, so a rig that crashes once in a while keeps being restarted. So does an OC sweep trial that finished since the last crash. 0 = never give up. CLI: --watchdog-restarts
  "watchdog_restarts": 5,
  // Additional independent mining instances per CPU/GPU (0..63). 0 means no copies; 1 means two instances. devices[].duplicates overrides this per physical device. CLI: --duplicate-devices
  "duplicate_devices": 0,
  // Mining intensity for every GPU that does not name its own in devices[]: how much work one launch is asked for, in units of 65536 nonces (1-4096). 0 = auto, which lets the algorithm choose. devices[].intensity is addressed by enumeration index and still wins where it is set, so this is the one to use for a whole rig. Shown as i<n> in the mining table's cfg column. CLI: --intensity
  "intensity": 0,
  // How many CPU threads mine. 0 = auto, which holds back one processor on a small machine and two above 8 threads, so the miner's own threads - and yours - are not competing with workers. A negative value leaves that many available logical processors free for other work (-4 uses 28 of 32), with at least one mining thread. Set it to the full thread count to mine on everything. Caps every CPU pool the run starts, including an algorithm's own - Pearl's share prover used to size itself from the machine and ignore this. Movable while mining with the console's [t]/[T] keys. CLI: --cpu_threads
  "cpu_threads": 0,
  // Which processors mine, as a list: "0-7,16,18". Takes PRECEDENCE over cpu_threads, since it names the processors outright. Everything not listed is left for the miner's management threads. CLI: --cpu_affinity
  "cpu_affinity": "",
  // Measure each GPU's host<->device PCIe bandwidth once at startup, for algorithms that stream results off the GPU and use it as a hard ceiling (warthog); other algorithms skip it. Costs ~1s per GPU. CLI: --bandwidth-test
  "bandwidth_test": true,
  // Per-copy buffer size for that measurement, in MiB. Large enough to measure throughput rather than launch latency
  "bandwidth_test_mb": 64,
  // Dev-fee TEST CYCLE: mine for you this many seconds, then for the algorithm's author, and repeat. 0 = off, the normal schedule. The real one pays the fee as a time debt, so its first slice is five minutes into a run and its second an hour later - correct, and impossible to sit and watch. This makes the whole cycle visible in a minute: the switch, the dev pool's subscribe, the switch back, your own work resuming. A diagnostic, not a tuning knob - the cycle can only ever pay MORE than the declared fee, never less. CLI: --test-dev-fee <user_s>[:<dev_s>]
  "test_dev_fee_user_seconds": 0,
  // How long each dev leg of that cycle runs. 0 = the same as test_dev_fee_user_seconds, so a bare `--test-dev-fee 30` is 30 seconds each way. Raised automatically if the split you asked for would come to less than the declared fee
  "test_dev_fee_dev_seconds": 0,
  "pools": [
    {
      // Pool URL (CLI: -p / --pool / --url; stratum+ssl:// for TLS). Repeat the flag for backups - the first is the primary and the rest are rotated through on disconnection
      "url": "stratum+tcp://us.pearl.herominers.com:1200",
      // Payout wallet address (CLI: -w / --wallet)
      "wallet": "<your wallet address>",
      // Worker / rig name; sent to the pool as wallet.worker (CLI: --worker)
      "worker": "rig",
      // Password (CLI: --pass; note -p is the POOL URL, as in bzminer 1.x)
      "pass": "x",
      // Algorithm (CLI: -a / --algo). Active pools are grouped by algorithm and every algorithm mines AT ONCE, each on its own devices: entries sharing an algorithm are one group, primary first, the rest its failovers
      "algo": "pearl",
      // stratum+ssl: verify the pool's TLS certificate chain + hostname (CLI: --ssl-verify)
      "ssl_verify": false,
      // LEGACY combined login, sent verbatim instead of wallet.worker. Only for a pool that wants something other than that shape - set wallet and worker instead (CLI: -u / --user)
      "user": "",
      // WHICH devices mine this pool's algorithm when the rig runs more than one: device numbers, pci ids, '!' exclusions, and the types cpu, gpu, nvidia, amd, intel, none. Bare entries = only those ("nvidia", "0,2"), '!' entries = everything but those ("!cpu" = this algorithm stays off the CPU and the others keep it; "!1" = all but device 1), "none" = nothing on this rig (an algorithm this rig only PROXIES). This is the per-algorithm form of device_types / device_select, which are rig-wide. Empty = every device this algorithm can use. Any device mines any number of algorithms side by side (one context each, or a plugin's dual-mining route for a pair that has one), and the CPU's threads are split among them; to keep algorithms on different cards, give each its own list. Two entries of the same algorithm naming DIFFERENT devices are two groups (CLI: --devices<N>, or --cpu<N> 0 / --nvidia<N> 0 / --amd<N> 0 / --intel<N> 0 for one type)
      "devices": "",
      // How many of the rig's CPU threads this algorithm gets when it shares the CPU with another. 0 = an even share of the rig-wide cpu_threads budget. Placed on unused processors first; counts that add up to more than there are overlap and share (CLI: --cpu_threads<N>)
      "cpu_threads": 0,
      // ...or the processors this algorithm mines on, named outright ("0-7,16"). Wins over cpu_threads and is honoured exactly, overlaps included (CLI: --cpu_affinity<N>)
      "cpu_affinity": "",
      // Serve this algorithm's work to OTHER bzminer instances on this TCP port: this instance keeps the one pool connection, and every bzminer started with -p bzproxy://<this host>:<port> mines the same jobs through it. Their shares go upstream from here, and each instance is shown here as one light-blue row with its hashrate, power and devices. The port is TLS. Each rig keeps its own dev fee and pays it through a tunnel this proxy opens to the algorithm's fee pools, so the rigs need no internet of their own; this proxy signals its own slice so the farm pays in one window. A proxy may mine on its own devices as well, or on none (--devices none). 0 = off. Per algorithm, like devices (CLI: --proxy_port<N>)
      "proxy_port": 0,
      // Algorithms THIS pool offers when algo is mo. Empty uses mo.algos above. Two mo pools are two connections in the one miner: the pool picks one algorithm per connection, so the GPUs and the CPU each get their own list and their own devices. cn is cn/gpu. Clocks for each algorithm are oc_algos.<algo> (CLI: --mo-algos<N>, --oc-algo)
      "mo_algos": ""
    }
  ],
  "devices": [
    {
      // WITHOUT pci: the enumeration ordinal this entry configures (counts EVERY device enumerated, so disabling one does not renumber the others). WITH pci: the device NUMBER that card is given - what --devices and pools[].devices select it by, and the order the mining table lists devices in; cards not renumbered keep enumeration order and fill the numbers left over. Omitted (-1) = this entry addresses whatever pci says and nothing else, so an entry that only names a card cannot also configure device 0
      "index": -1,
      // Mining intensity: how much work one GPU launch is asked for, in units of 65536 nonces (1-4096). 0 = auto, which is 64. Higher keeps the card busy longer per launch; lower picks up a new job sooner. Shown as i<n> in the mining table's cfg column
      "intensity": 0,
      // Additional copies of this physical device (0..63); -1 inherits duplicate_devices. Copies have separate selection IDs and mining state, sharing physical sensors and clocks
      "duplicates": -1,
      // Whether to mine on this device. To turn off a whole vendor or the CPU instead, use device_types below
      "enabled": true,
      // WHICH card this entry is, as "domain:bus:device" - written by bzminer on first run, and the field entries are matched on. Preferred over index, which moves when a card is added or removed
      "pci": "",
      // The card's name, written by bzminer so the file says what it means without the rig in front of you. Not read back - pci is the key
      "name": "",
      // The card's architecture ("Ampere", "RDNA3"), written by bzminer. Not read back
      "architecture": "",
      // The board's PCI subsystem pair, "vendor:device" - written by bzminer. The device id alone names the CHIP, which is the same on a reference card and a partner's; this names the board. Not read back
      "pci_subsystem_id": "",
      // This card's core VF-curve offset in MHz. Empty = use the global oc.core_clock_offset
      "core_clock_offset": "",
      // This card's memory VF-curve offset in MHz. Empty = use the global oc.memory_clock_offset
      "memory_clock_offset": "",
      // This card's board power cap in watts. Empty = use the global oc.power_limit. Outside the card's own range it is set to the card's minimum or maximum, and the log says which
      "power_limit": "",
      // Pin THIS card's core clock in MHz (0 = unlock). Empty = use the global oc.lock_core_clock. A lock pins the clock where an offset shifts the curve and still lets it boost - a card can carry both
      "lock_core_clock": "",
      // Pin THIS card's memory clock in MHz (0 = unlock). Empty = use the global oc.lock_memory_clock. Only accepted at one of the board's own supported clocks; bzminer says which one you will get if you ask for another
      "lock_memory_clock": "",
      // Run THIS card's locked core clock at this voltage, in mV (0 = release). Empty = use the global oc.lock_core_voltage
      "lock_core_voltage": "",
      // THIS card's core voltage offset in mV, negative = undervolt (0 = stock); AMD, and NVIDIA through its core offset. Empty = use the global oc.core_voltage_offset
      "core_voltage_offset": "",
      // THIS card's crossbar (XBAR) clock ratio as a fraction of the core clock, 0.1..1.2 (0 = stock); dual-rail NVIDIA cards only. Empty = use the global oc.xbar_ratio
      "xbar_ratio": "",
      // THIS card's crossbar/MSVDD minimum voltage floor in mV (0 = stock); dual-rail NVIDIA cards only. Empty = use the global oc.xbar_min_voltage
      "xbar_min_voltage": "",
      // This card's fan: a fixed duty ("70") or a temperature curve, same syntax as oc.fan_speed. Empty = use the global one
      "fan_speed": "",
      // Named oc_profiles entry for this card. Includes its base oc and oc_algos settings, in both switching and fixed mining. Explicit card knobs win. CLI: --oc-profile <device>=<name>
      "oc_profile": ""
    }
  ],
  "device_types": {
    // Mine on NVIDIA devices. RIG-WIDE: false keeps them out of EVERY algorithm the rig mines; to keep them out of one algorithm of several, put "!nvidia" in that algorithm's pools[].devices (CLI: --nvidia, or --nvidia2 0 for algorithm 2 alone)
    "nvidia": true,
    // Mine on AMD devices. Rig-wide, as above: "!amd" in pools[].devices is the per-algorithm form (CLI: --amd, or --amd2 0)
    "amd": true,
    // Mine on Intel devices. Rig-wide, as above: "!intel" in pools[].devices is the per-algorithm form (CLI: --intel, or --intel2 0)
    "intel": true,
    // Mine on integrated GPUs (a CPU's built-in graphics). A filter across the vendors, not a vendor: false keeps every integrated GPU out and leaves the discrete cards alone; "!igpu" in pools[].devices is the per-algorithm form (CLI: --igpu 0, --igpu2 0, or --devices !igpu). Naming it on the command line (--igpu) mines on the integrated GPUs only
    "igpu": true,
    // Written by the command line's bare --igpu: integrated GPUs mine whatever their vendor flag says. Leave it alone in a config file unless you mean it
    "igpu_named": false,
    // Mine on the CPU. RIG-WIDE: false takes the CPU away from EVERY algorithm. A rig mining two algorithms that wants the CPU on only one of them leaves this true and puts "!cpu" in the OTHER algorithm's pools[].devices (CLI: --cpu, or --cpu2 0 for algorithm 2 alone)
    "cpu": true
  },
  "oc": {
    // Board power cap in watts. One value for every card, or a per-device list ("160,180"). A value outside a card's own range is set to that card's minimum or maximum rather than ignored, and the log says so. NVIDIA only. Like every setting in this block it needs bzminer running as administrator (Windows) or root (Linux); without that each one is refused, with a warning (CLI: --oc-power-limit)
    "power_limit": "",
    // Core VF-curve offset in MHz (CLI: --oc-core-clock-offset)
    "core_clock_offset": "",
    // Memory VF-curve offset in MHz (CLI: --oc-memory-clock-offset)
    "memory_clock_offset": "",
    // Pin the core clock in MHz instead of letting boost wander; 0 = unlock (CLI: --oc-lock-core-clock)
    "lock_core_clock": "",
    // Pin the memory clock in MHz; 0 = unlock (CLI: --oc-lock-memory-clock)
    "lock_memory_clock": "",
    // Run the LOCKED core clock at this voltage, in mV - what Afterburner calls locking a voltage to a frequency, and an undervolt when the voltage is below what the card would use. Needs lock_core_clock, and replaces core_clock_offset: bzminer reads the card's voltage/frequency curve and sets the offset that puts this voltage at the locked clock, then says which voltage it landed on (the curve moves in steps, so it can be one step off). 0 = release. NVIDIA (Windows and Linux): by moving the core offset, bounded by the card's own minimum and maximum voltage, and HELD there - the curve shifts as the card warms, so bzminer re-checks it every 5 s and moves the offset back; a card with no core offset (CMP 170HX) cannot take it. Intel Arc: by rewriting the card's voltage curve (the whole curve moves so the locked clock lands on this voltage, within -150..+60 mV of the card's own), which Intel refuses until YOU accept its overclock waiver - set accept_intel_waiver. Console: oc clock=2400 voltage=800 (CLI: --oc-lock-core-voltage)
    "lock_core_voltage": "",
    // AMD (RDNA2 and newer): offset the WHOLE core voltage/frequency curve by this many mV, negative = undervolt - AMD's voltage offset, the one LACT and Adrenalin set. Needs no clock lock: the card keeps boosting, at less voltage for every clock. Clamped to the card's own range (RDNA3 -450..0, RDNA4 -200..0) and never above 0. NVIDIA (-250..0): its driver has no such setting, so bzminer reads the card's curve and sets the core offset that undervolts by at most this many mV anywhere in the card's voltage range - about that much at the top, less lower down where the curve is steeper - and says how much typically; it replaces core_clock_offset. One value or a per-device list (CLI: --oc-core-voltage-offset)
    "core_voltage_offset": "",
    // Dual-rail NVIDIA cards (RTX 3080/3090, 5070 Ti/5080/5090): run the crossbar (XBAR) clock at this fraction of the core clock, 0.1..1.2, e.g. "0.6" (0 = restore stock). One value or a per-device list (CLI: --oc-xbar-ratio)
    "xbar_ratio": "",
    // Dual-rail NVIDIA cards: lower the crossbar/MSVDD minimum voltage floor to this many mV, e.g. "675" (0 = restore stock); pair with xbar_ratio. One value or a per-device list (CLI: --oc-xbar-min-voltage)
    "xbar_min_voltage": "",
    // Fixed duty ("60") or a temperature curve: t:<target>[<min>-<max>] for CORE temp, th:... for HOTSPOT, tm:... for MEMORY, e.g. "t:60[25-75] tm:80[50-100]". With several clauses the one demanding the most cooling wins. The fan moves about a point per second toward the target, so it settles instead of hunting; add a:<1-10> to set how hard it chases (see fan_aggressiveness). NVIDIA and AMD; an Intel card reports its fan but exposes no way to drive it (CLI: --oc-fan-speed)
    "fan_speed": "",
    // How hard a fan curve chases its target, 1 (gentle: slow and quiet, about a third of the default rate) to 10 (aggressive: about four times it, for a card that runs close to its limit). 0 = the default, 5: about a point of fan per degree off target per second, at most two points a second. A curve's own a:<n> wins over this; no effect on a fixed duty. Live: the dashboard's Tune panel and the console (oc 0 fan=t:60[25-75],a:8) (CLI: --oc-fan-aggressiveness)
    "fan_aggressiveness": 0,
    // Apply the whole startup overclock this many milliseconds AFTER the pool connects, instead of at startup. A card clocked before it has a job can crash on its first launch, and a rig that never reaches its pool is never clocked. Mining only - monitoring mode has no pool and applies immediately. 0 = at startup (CLI: --oc-delay-ms)
    "delay_ms": 0,
    // null = on an algorithm switch, reset a card this run overclocked (a card with no OC asked of it is never touched); false = preserve external OC; true = reset before applying OC (CLI: --oc-reset [true|false])
    "reset": null,
    // Intel Arc: accept Intel's overclock waiver, which Intel requires before any VOLTAGE change (lock_core_voltage). Intel records that YOU accept a shorter life for the card; bzminer never accepts it for you, and without this the voltage knob stays refused (CLI: --oc-accept-intel-waiver)
    "accept_intel_waiver": false,
    // NVIDIA: undervolt each mining card at its locked core clock (lock_core_clock is required), giving up at most power_tuner_loss percent of its rate for power. bzminer measures the starting point, raises the core offset a VF step at a time until the card faults or slows, then lowers the lock while the rate stays within the budget, and keeps the best TH/W point one step clear of any fault. Faults restart the worker and tuning resumes; expect 15-30 minutes per card, best done one card at a time. The result is saved per card, algorithm and starting overclock in power-tuner.json and reused on later starts; a fault in service moves it down a step (CLI: --oc-power-tuner)
    "power_tuner": false,
    // Most rate the power tuner may give up, in percent of the starting point, 0.1-25 (CLI: --oc-power-tuner-loss)
    "power_tuner_loss": 4.5,
    // Forget the saved power tuner result for the current setup and tune again (CLI: --oc-power-tuner-reset)
    "power_tuner_reset": false
  },
  "sweep": {
    // Test overclocks on one GPU and one algorithm. Supply -p on the command line to mine live. Otherwise use a local benchmark. Explicit OC settings stay fixed (--oc-sweep)
    "enabled": false,
    // Keep mining on the live pool with the selected overclock (--oc-sweep-apply)
    "apply": false,
    // Minutes between price checks once mining continues with a sweep's overclock: the coin's price, difficulty and block reward are looked up again, and the card moves to another overclock the sweep confirmed if that now earns more. 0 turns it off, otherwise 5..10080. Needs sweep.coin and a profit or balanced target (--oc-sweep-price-check)
    "price_check": 60,
    // Mine with the winner of a saved sweep instead of sweeping: latest takes each card's newest finished sweep for its algorithm from sweep.output, identical does too and gives a card without one the newest sweep of a card of the same model, or name one sweep.json (--oc-sweep-use)
    "use": "",
    // Start a new sweep instead of continuing one that an earlier launch left unfinished (--oc-sweep-new)
    "fresh": false,
    // Try overclocks again that crashed this card in an earlier sweep (--oc-sweep-retry-unstable)
    "retry_unstable": false,
    // For a sweep nobody watches: start this command again when the PC boots until the sweep ends, and restart the PC when a trial costs it the card, at most five times. Needs root on Linux (systemd) or an administrator on Windows, where it starts once the user has signed in (--oc-sweep-reboot)
    "auto_reboot": false,
    // Set by bzminer on the launch that sweep.auto_reboot makes
    "boot": false,
    // Set by bzminer: coin_price was typed, so a price check leaves it alone
    "own_price": false,
    // Set by bzminer: coins_per_th was typed, so a price check leaves it alone
    "own_yield": false,
    // Length of one OC trial in seconds, warmup included, 10..3600 (--oc-sweep-seconds)
    "seconds": 90,
    // GPU temperature limit in C, 40..95 (--oc-sweep-max-temp)
    "max_temp": 80,
    // Power limit in watts, 0 for automatic, up to 5000 (--oc-sweep-max-power)
    "max_power": 0,
    // Lowest power limit to try in watts, 0 for automatic (half the highest) (--oc-sweep-limit-power <min>:<max> sets this and max_power)
    "min_power": 0,
    // Ranges the sweep stays inside, e.g. {"core_clock":{"min":1200,"max":1800},"core_voltage":{"min":750,"max":850}}. Knobs: core_clock, memory_clock, core_offset, memory_offset (MHz), core_voltage, voltage_offset, xbar_min_voltage (mV), xbar_ratio. Core clock, memory clock and core offset are searched anyway; the others are only searched when they have a range. On AMD the clocks are the card's highest clocks (--oc-sweep-limit-core-clock 1200:1800 and so on)
    "limits": {},
    // Choose quick, normal or exhaustive (--oc-sweep-mode)
    "mode": "normal",
    // Choose auto, efficiency, hashrate, profit or balanced. Auto uses profit when prices are supplied and efficiency otherwise (--oc-sweep-target)
    "target": "auto",
    // Directory for reports and measurements (--oc-sweep-output)
    "output": "oc-sweeps",
    // Recalculate a saved sweep.json without mining. Omitted economics keep their recorded values (--oc-sweep-recalculate)
    "recalculate": "",
    // Look up this coin's price and daily yield before the sweep, e.g. prl. coin_price and coins_per_th override it. Needs electricity (--oc-sweep-coin, coins: --list-coins)
    "coin": "",
    // Three-letter currency for the coin price lookup. Give electricity in the same one (--oc-sweep-currency)
    "currency": "USD",
    // Electricity cost per kWh below 1e20, 0 for free, -1 for unspecified (--electricity-cost)
    "electricity": -1,
    // Gross daily revenue per TH/s below 1e50 in the same currency as electricity, -1 for unspecified (--revenue-per-th)
    "revenue": -1,
    // Price per coin, used with coins_per_th in place of revenue, -1 for unspecified (--coin-price)
    "coin_price": -1,
    // Gross daily coins per TH/s, -1 for unspecified (--coins-per-th)
    "coins_per_th": -1,
    // Pool fee percent from 0 to below 100, -1 for unspecified (--pool-fee)
    "pool_fee": -1,
    // Power supply efficiency percent from 0.01 to 100, -1 for unspecified (--psu-efficiency)
    "psu_efficiency": -1
  },
  "earnings": {
    // Minutes between lookups of the mined coin's price, difficulty and block reward for the profit/day figures, 30..10080. 0 = never look anything up (--earnings-interval)
    "interval": 180,
    // The coin you mine when several share its algorithm, e.g. rvn for kawpow. Comma-separated for more than one algorithm (--earnings-coin, coins: --list-coins). The electricity price, currency and fees are sweep.electricity, sweep.currency, sweep.pool_fee and sweep.psu_efficiency
    "coin": ""
  },
  "utilities": {
    // Allowlisted utility IDs to complete before mining starts; any failure stops startup. CLI: --startup-utility ID (repeatable). List IDs with --list-utilities; run once with --utility ID. Empty by default.
    "startup": []
  },
  "mo": {
    // Algorithms a MoneroOcean connection offers when that pool leaves mo_algos empty. Comma-separated registry names. Empty offers kawpow, ergo, etchash, cn/gpu, pearl and c29. randomx is not in that list; a pool that should mine it names randomx in its own mo_algos. A password of worker~algo is a pin and is removed, because a pin disables switching (CLI: --mo-algos)
    "algos": "",
    // Where measured hashrates are kept, per PCI id per algorithm, so the next start can log in without measuring again (CLI: --mo-cache)
    "cache": "mo-perf.json",
    // How long to hash each uncached algorithm before the login. The wait for the first hash is extra, up to three minutes. 0 uses the cache only and skips anything it does not cover (CLI: --mo-benchmark-seconds)
    "benchmark_seconds": 30,
    // algo-min-time sent to the pool: how long it should stay on an algorithm before picking another. The miner switches when the job's algorithm changes (CLI: --mo-min-time)
    "min_time_seconds": 120,
    // Ignore the cache and measure every offered algorithm this start (CLI: --mo-rebenchmark)
    "rebenchmark": false,
    // Opt-in measured dual switching: 0 disables; 2..6 shortlists the most profitable solo algorithms and tests each unordered pair. Fresh solo/pair calibration is required every start. GPU-only connections with matching device rosters. CLI: --mo-dual [2..6] (bare means 2)
    "dual_top": 0,
    // Measured seconds per solo or pair after algorithm-specific warmup (30..3600). Each pair also runs solo controls before and after. CLI: --set mo.dual_seconds=30
    "dual_seconds": 30,
    // MoneroOcean public pool_statistics profitability endpoint; quotes rank expected payout after existing fees, before electricity costs
    "profit_url": "https://api.moneroocean.stream/pool/stats",
    // Profitability refresh interval (10..3600 seconds)
    "profit_refresh_seconds": 60,
    // Maximum quote age, from refresh interval through 86400 seconds. Stale quotes disable pairs and select measured solo operation
    "profit_max_age_seconds": 300,
    // Minimum expected payout improvement (0..100 percent) before entering a pair or switching modes. min_time_seconds also controls local residence time
    "dual_gain_percent": 3,
    // JSON benchmark report with concurrent rates, solo controls, clock owner and OC signature. Report is never reused as fresh calibration. Empty disables writing
    "dual_report": "mo-dual-perf.json"
  }
}
```


## If something goes wrong

The first forty lines of the log name the build, the config file, the CPU, every
device found and the pool being tried. Start there, then:

| | |
|---|---|
| no profit column | the coin's price is not known yet, or several coins share the algorithm. Press `o` for the `earnings` screen: the note beside the coin says which. See [Which coins](#which-coins) |
| revenue but no profit | add `--electricity-cost` with your price per kWh |
| no GPUs found | update the GPU driver; `--gpu-info` shows what bzminer can see |
| the miner keeps restarting (`worker restarted after ...`) | that line says how the worker ended, and on Windows it spells the exit code out (`code=-1073740791 [0xC0000409 fast-fail - ...]`). A crash report with the failing thread's stack sits just above it in the log file, headed `===== bzminer worker crash =====`: send that part of the log. A `0xC0000409` with no report above it ended before any handler could run - a failed stack check, or a failure inside another vendor's DLL such as the GPU driver - and Windows does not record it either, so include your driver version and what was mining. When the web dashboard or API was in use, the line also says which requests were being answered (`web requests in flight: GET /api/oc ...`, or the last one and how long before the exit it finished): say whether a dashboard tab or a monitoring tool was open |
| slow startup before the first job | look for the `startup:` lines for compute device discovery, mining device setup, GPU inventory, and initial overclocks. Set `--logfile-level debug` to include shorter stages |
| CUDA did not enumerate a card | compare `nvidia-smi -L` with `bzminer --gpu-info` in the same terminal. Check that the installed NVIDIA driver supports the missing card and that `CUDA_VISIBLE_DEVICES` includes it if set. On Linux, `backend cuda: cuInit failed` is followed by the cause bzminer found: `CUDA_VISIBLE_DEVICES`, a CUDA library from a different driver release than the loaded kernel module (reboot after a driver update), or a missing `nvidia_uvm` module. CUDA needs that module even when `nvidia-smi` and overclocking work. Running as root, bzminer loads it itself; otherwise run `sudo modprobe nvidia-uvm` |
| `cn/gpu` on a GTX 1050 or P106 | bzminer ships a CUDA 12 Pascal kernel. The CUDA version in the startup banner is the version reported by the driver. If the log says compute execution was blocked by the integrity check, follow any environment hint shown and include the support reference when reporting the issue |
| a GPU is listed at startup but never mines | the log says why on its own line — no kernel for that architecture, a driver too old to load one, or not enough VRAM for the algorithm's table |
| Windows: some cards say `device allocation failed` while they show VRAM free | Windows reserves room in RAM + page file for all the GPU memory a miner allocates, so a rig with many cards and little RAM runs out of that before the cards run out of VRAM. Set a fixed page file (System → Advanced system settings → Performance → Advanced → Virtual memory) of at least the per-GPU figure the error line gives, times the number of cards. A fixed size works better than "system managed", which grows too late for startup |
| which NVIDIA driver | a CUDA 12 driver is enough: R525 or newer, and R570 or newer for RTX 50 series. A CUDA 13 driver (R580 or newer) adds a few faster kernels — Pearl on the RTX 4090 and H100, Quantus on RTX 30 series and the RTX 4090 — and is required for datacenter Blackwell (B200, B300) and for LLM inference on RTX 50 series. On an older driver those cards mine with their standard kernel instead |
| pool rejects shares | almost always the wallet — press `u` to see exactly what is being sent, and check it is an address for the coin you are mining |
| Pearl pool rate trails the miner | Compare `poolhr` with `avghr` over the same run. Check for reconnects and shares waiting for a reply. A CUDA device needs one completed search to estimate interrupted work, so the rate may take longer to appear if jobs change rapidly at startup. |
| Pearl shares arrive late after a job change | The RTX 3060 can stop obsolete work even when early submission is unavailable. It can send proofs during a search with queueing disabled. CUDA retries failed early proofs on the device and reuses smaller buffers when pinned memory is scarce. If the final result copy fails, bzminer reads the completed batch again. On Windows, RTX 30 series cards use a high-resolution timer when available to check for job changes. |
| Pearl shares stay pending after a disconnect | Pending means the miner never received a verdict. Check that worker on the pool website. If uploads stall repeatedly, try a different pool region. On supported Windows and Linux connections, bzminer asks TCP to time out after 15 seconds of unacknowledged data. This does not limit the time a pool can spend verifying a delivered proof. |
| overclock does nothing | on Linux these are privileged; run as root. The miner reports which knob the driver refused and why |
| dashboard not reachable | check `http_address` is not `127.0.0.1` (the default `0.0.0.0` listens on every interface) and that the rig's firewall allows port 4014 |
| warthog finds nothing | it needs both a GPU and the CPU; check neither is disabled |
| ergo skips a card | the ~2 GB table has to fit in VRAM alongside everything else on the card |
| randomx or zecnero is slow | it wants 2080 MB plus 2 MB per thread and huge pages; the startup line says which it got, and a CPU without AES runs it much slower |
| randomx or zecnero caps at a different hashrate on every restart | it is not on huge pages. The startup line says so and why: on Windows grant "Lock pages in memory" (secpol.msc) to the account and log out and back in; on Linux run as root so bzminer can grow the hugepage pool, or reserve it first. Huge pages come from memory that fragments while the machine runs, so a rig that gets them sometimes and not others lands on a different figure each time and holds it |
| a second algorithm is not mining | one process mines one algorithm — see [mining several at once](#mining-several-algorithms-at-once) |
| a message about MSR tweaks | CPU register tuning is an *optional* speed-up, not a requirement — mining carries on without it. On Windows it needs PawnIO (`scripts/install-pawnio.bat`); being an administrator is not by itself enough. On Linux it needs the `msr` module and access to `/dev/cpu/*/msr`. Run with `--log-level debug` to see which register was refused |
| xelis hashrate lower than an older bzminer | xelis now publishes a rate it measures itself, where the older figure was derived and read high — the same card doing the *same* work reports a smaller number. Compare accepted shares over a fixed period instead; that is the same unit in both versions, and by that measure this build is faster |

More detail: `--log-level debug`, or `--log-level network` for the raw pool
conversation. The log file sits next to the binary and its name is printed at
startup.

**Reporting a bug** — please include your OS, GPU models and driver version, the
algorithm and pool, and the first ~40 lines of the log. For sensor or overclock
problems, `--list-metrics` and `--gpu-info` output help.

## Dev fee

Some algorithms mine to the developer for a small share of the time. Each declares
its own, it is in [the table at the top](#algorithms-and-coins), and it is printed
in the log at startup — so you can see it before committing a rig, not discover it
later. `sha256d`, the open-source example, has none.

Every line about it is tagged `[dev fee]`, and each slice announces both ends:

```
[dev fee] warthog 2% - announced here, and at START and END of every slice
[dev fee] START - mining for the warthog developer on stratum+ssl://ussw.vipor.net:5120 (2.00% -> 13 pools (split evenly))
[dev fee] END - back to your pool stratum+ssl://us.vipor.net:5120 (paid 1.94% of this run so far, aiming for 2.00% -> 13 pools (split evenly))
```

The fee is paid as a **time debt** rather than on a fixed clock: the first slice
lands about five minutes into a run and the next an hour later, and the running
total is what the schedule aims at. Dev-fee shares carry a worker name that says
which rig paid them, and they stay out of your own share table.

The fee is spread over several destinations rather than sent to one, so no single
pool sees all of it. **You do not have to be able to reach them all.** A
destination that will not connect is backed off, and after three failed attempts
it is dropped for the rest of the run — the others carry its share and the fee is
still paid in full. If you block some of these pools at your firewall, the miner
notices once and stops trying; it will not warn you about a pool you blocked on
purpose.

**The fee is owed in time, not in shares.** If *every* destination is
unreachable, the slices still run — the rig keeps hashing and submits nothing for
their duration, so the time is taken whether or not there is anywhere to spend
it. Blocking the pools therefore costs you exactly what paying the fee costs you,
and gains you nothing; unblocking any one of them turns that time back into
shares for the developer instead of into nothing for anybody:

```
[dev fee] none of the 13 destinations could be reached. The fee is owed in time, not in
shares, so each slice is now taken as idle mining: the rig keeps hashing and submits
nothing for its duration. Unblocking any one of them pays it as shares instead.
```

A destination that is merely *down* is a different case and is treated as one: it
is backed off and retried, and until it retires the debt simply accrues and is
paid in full later. Nothing goes idle for a pool that is coming back.

Your pool keeps serving work while the miner connects to the dev pool and waits
for its first job. During the slice, the miner keeps your connection open and
reads its jobs in the background. When the slice ends, your latest job goes to
the devices before the dev pool disconnects. If a device finishes a user share
as the fee starts, it can still submit that share through the user connection
that issued the job.

To watch a whole cycle without waiting out an afternoon:

```bash
./bzminer --test-dev-fee 30 -a xelis -p ... -w ...   # 30 seconds each way
./bzminer --test-dev-fee 30:10 -a xelis -p ... -w ... # 30 for you, 10 for the dev
```

It makes the switch, the dev pool's subscribe, the switch back and your own work
resuming all visible in a minute. It is a diagnostic, not a tuning knob: a split
that would come to *less* than the declared fee has its dev leg raised until it
does not, so the test cycle can only ever pay more.
