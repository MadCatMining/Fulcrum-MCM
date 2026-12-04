# Deploying Fulcrum-MCM (with Diminutivecoin support) on Debian

> **Version:** this guide targets **Fulcrum-MCM `v1.3.2`** (forked from upstream Fulcrum `v2.1.1`).
> The build produces a binary named **`Fulcrum-MCM`**; `./Fulcrum-MCM --version` prints
> `Fulcrum-MCM 1.3.2` and `Forked from Fulcrum v2.1.1`.

> **Upgrading to v1.1.x – v1.3.2**
> - **Most coins:** swap the binary and restart. The DB format is unchanged, so DIMI / IL8P / LYNX /
>   BCH / BTC / LTC servers resume indexing where they left off.
> - **DGC (Digitalcoin): delete the database and re-sync.** Digitalcoin left its own multi-algo
>   daemon for one built on the Lynx multi-chain codebase (subversion `/Digitalcoin:28.4.1/`). The
>   legacy `/Digitalcoin Core:` daemon is no longer recognised. Stop Fulcrum, empty its `datadir`,
>   point `bitcoind =` at the new daemon (default RPC port **7998**) and start it again. **Use v1.1.1
>   or later:** v1.1.0 misread DGC transactions and stops at block 8451, and a DB created by v1.1.0
>   must be wiped too.
> - **Fixed in v1.3.2:** a reorg deeper than `max_reorg` no longer destroys the database ("Failed to
>   rewind … delete the datadir"). Fulcrum now finds the fork point first and waits instead. See § 9.11.
> - **Fixed in v1.3.1:** with old daemons (UNO, NVC) Fulcrum no longer loses its daemon connections
>   at startup or after a daemon hiccup. Just swap the binary; nothing to configure.
> - **New in v1.3.0:** Novacoin (NVC), the first coin with a legacy 0.5.x-era daemon RPC. See § 9.9.
> - **New in v1.2.0:** Unobtanium (UNO), the first merge-mined (AuxPoW) coin. See § 9.8.
> - **New in v1.1.0:** the Lynx multi-chain family (Alioth, Borrelly, Cassiopeia, Delphinus, Enceladus,
>   Fenrir, Galatea, Halley, Indus). Each is detected automatically from its daemon's `/<Chain>:`
>   subversion. See § 9.7.

> **What's new in this fork**
> Per-coin behaviour has been refactored into a single declarative table
> (`src/CoinConfig.cpp`) plus a PoW-hash registry (`src/PoWHash.cpp`). The DIMI
> integration is now one struct literal in that table — and adding any further
> coin (Peercoin, Dash, PivX, Novacoin, etc.) means appending another struct
> literal and recompiling. See **§ 9. Adding a new coin** at the bottom of this
> document.
>
> Coins currently in the registry: **BCH, BTC, LTC, DIMI** (Diminutivecoin, Tribus),
> **DGC** (Digitalcoin; Lynx-based daemon, plain SHA256d chain), **IL8P** (Infiniloop,
> scrypt genesis), **LYNX** (Lynx core, scrypt genesis), and the **Lynx multi-chain family**:
> Alioth, Borrelly, Cassiopeia, Delphinus, Enceladus, Fenrir, Galatea, Halley, Indus (the same Lynx
> codebase built per `$NAME`, with the same scrypt-genesis → SHA256d PoS format), and **UNO**
> (Unobtanium, SHA256d, merge-mined / AuxPoW), and **NVC** (Novacoin, scrypt PoS, legacy RPC).
> Vendored block-ID hashes:
> **SHA256d, Tribus, Scrypt** (≈35 more names are reserved in the enum and throw until
> their sources are vendored). Three mechanisms added for the trickier PoS/altcoin
> formats, all driven from `CoinConfig` (details in § 9):
> - **`genesisBlockIdAlgo`** — hybrid coins that mine *only* the genesis block with an
>   exotic algo but use a different block-ID hash for every later (PoS) block. IL8P:
>   genesis = scrypt, all later blocks = SHA256d. (DGC does *not* set it: its genesis was
>   scrypt-mined, but its block **ID** is SHA256d.)
> - Neither mechanism is used by DGC: it kept its whole pre-Lynx chain, which has no tx `nTime`.
> - **`txTimestampMaxBlockVersion`** — Blackcoin "protocol-v2" coins that carried a
>   per-tx `nTime` until a switch that bumped the block header version. IL8P: blocks
>   with header `nVersion ≤ 7` carry tx `nTime`; later (BIP9) blocks do not.
> - **block-ID hash abstraction** (`PoWHashAlgo` + `HashHeaderForAlgo`) — coins whose
>   block *identifier* is a non-SHA256d hash (DIMI = Tribus, IL8P genesis = scrypt).
> - **`hasAuxPow`** — merge-mined coins whose blocks carry an AuxPoW proof between the header
>   and the transactions (UNO). The proof is removed before the block is parsed.
> - **`txTimestampAlways`** — Peercoin/Novacoin rule: every tx carries `nTime`, in every era (NVC).
> - **`legacyRpc`** — 0.5.x-era daemons without `getnetworkinfo` / `getblockchaininfo` /
>   `getblockheader` / `getmempoolinfo` / `estimatefee` (NVC). See § 9.9.
> - **`lacksGetZmqNotifications`, `lacksUptimeRpc`** — skip the startup probes for RPCs an old daemon
>   doesn't have (DIMI, UNO, NVC). See § 9.10.

> **Important — binary portability**
> The binary compiled on this Nobara/Fedora machine was built with **gcc 15.2.1**
> and **Qt 6.10.3**. Debian's libraries are older (bookworm: Qt 6.4 / GCC 12,
> trixie: Qt 6.8 / GCC 14). Copying the Fedora binary to Debian will fail at
> startup with errors like `version 'GLIBCXX_3.4.3x' not found` or undefined Qt
> symbols. **Build Fulcrum on the Debian host** (or in a Debian container) so it
> links against Debian's own Qt6 / libstdc++ / glibc. That is what this guide does.
>
> **Or skip building entirely:** each GitHub release ships a **fully static, portable** Linux
> binary (`Fulcrum-MCM-x86_64-linux`, runs on any x86-64 distro and CPU, Intel or AMD) plus Windows
> `.exe`s. Download it from
> <https://github.com/MadCatMining/Fulcrum-MCM/releases/latest>, or use the installer in
> `contrib/install/`. Then continue at § 5.

---

## 1. Get the source (with the DIMI changes) onto the Debian host

The DIMI changes live in this working tree. Copy the whole source tree to the
Debian host, e.g.:

```bash
# from this Fedora machine:
rsync -a --exclude build --exclude build-test /home/rob/Public/Fulcrum-MCM/ \
      user@debian-host:~/Fulcrum-MCM/
```

(Or commit the changes to a branch and `git clone` it on the Debian host.)

## 2. Install build dependencies on Debian

```bash
sudo apt update
sudo apt install -y build-essential qt6-base-dev qt6-base-dev-tools \
                    zlib1g-dev libbz2-dev libzstd-dev pkg-config git
# Optional features (auto-detected by qmake if present):
#   libzmq3-dev        -> ZMQ block/tx notifications
#   libminiupnpc-dev   -> UPnP port mapping
```

- `qt6-base-dev` + `qt6-base-dev-tools` provide `qmake6`, QtCore and QtNetwork
  (the only Qt modules Fulcrum uses).
- `zlib1g-dev` + `libbz2-dev` (and `libzstd-dev`) are needed to link the bundled
  static RocksDB. RocksDB itself ships prebuilt in `staticlibs/rocksdb/`, so no
  `librocksdb-dev` is required. (If you'd rather use Debian's system RocksDB,
  `sudo apt install librocksdb-dev` and qmake will auto-detect and use it.)

## 3. Build

```bash
cd ~/Fulcrum-MCM
mkdir -p build && cd build
qmake6 ../Fulcrum.pro
make -j"$(nproc)"
```

The binary is `~/Fulcrum-MCM/build/Fulcrum-MCM`. Verify:

```bash
./Fulcrum-MCM --version
# -> Fulcrum-MCM 1.1.1 (Release <commit>)
#    Forked from Fulcrum v2.1.1
```

## 4. Runtime dependencies (if you build on one Debian box and run on another)

A minimal Debian run host of the **same release** needs only:

```bash
sudo apt install -y libqt6core6 libqt6network6 zlib1g libbz2-1.0 libzstd1
```

(`libqt6network6` transitively pulls `libssl3`, ICU, PCRE2, etc.) On the machine
where you built, these are already satisfied.

## 5. Point Fulcrum at diminutivecoind

`diminutivecoind` must have an RPC interface enabled and (for best performance)
ZMQ. In `~/.diminutivecoin/diminutivecoin.conf`:

```
server=1
rpcuser=YOUR_RPC_USER
rpcpassword=YOUR_STRONG_PASSWORD
rpcport=YOUR_RPC_PORT
# txindex is recommended so Fulcrum can fetch arbitrary transactions:
txindex=1
# Optional but recommended (faster mempool sync):
# zmqpubhashblock=tcp://127.0.0.1:8433
```

Restart `diminutivecoind` and let it finish reindexing if you just enabled
`txindex`.

## 6. Create a Fulcrum config

Save as `~/fulcrum.conf` (a full annotated template is at
`doc/fulcrum-example-config.conf`):

```
# Where Fulcrum stores its database (must exist / be writable):
datadir = /home/USER/fulcrum-db

# Diminutivecoin RPC connection (must match diminutivecoin.conf):
rpcuser = YOUR_RPC_USER
rpcpassword = YOUR_STRONG_PASSWORD
bitcoind = 127.0.0.1:YOUR_RPC_PORT

# Listen interfaces for Electrum clients:
tcp = 0.0.0.0:50001
# ssl = 0.0.0.0:50002          # requires 'cert' and 'key' below
# cert = /path/to/fullchain.pem
# key  = /path/to/privkey.pem

# Diminutivecoin has no Electrum peer network, so leave peering off:
peering = false

# Optional admin RPC (local only) for `FulcrumAdmin` tooling:
# admin = 127.0.0.1:8000

# How many blocks of undo data to keep for chain reorgs (default 100, the minimum).
# Worth raising on small or slow chains; see § 9.11:
# max_reorg = 1000
```

```bash
mkdir -p ~/fulcrum-db
```

## 7. Run

```bash
cd ~/Fulcrum-MCM/build
./Fulcrum-MCM ~/fulcrum.conf
```

On first start you should see it detect the coin, e.g. a log line confirming the
backend is Diminutivecoin (subversion `/Diminutivecoin:13.1.2/`), followed by
block synchronization. Initial sync downloads and indexes the whole chain.

## 8. systemd service

A ready-made, hardened unit ships at
`contrib/diminutivecoin/fulcrum-diminutivecoin.service`. Pick one of the two
setups below.

### Option A — Dedicated system user (recommended)

Works with the unit's security hardening (`ProtectHome=true`). Put the binary,
config and data in system paths:

```bash
sudo install -m755 ~/Fulcrum-MCM/build/Fulcrum-MCM /usr/local/bin/Fulcrum-MCM
sudo useradd --system --no-create-home --shell /usr/sbin/nologin fulcrum
sudo install -d -o fulcrum -g fulcrum /var/lib/fulcrum-diminutivecoin
sudo install -m640 -o fulcrum -g fulcrum ~/fulcrum.conf /etc/fulcrum-diminutivecoin.conf
# then edit /etc/fulcrum-diminutivecoin.conf:  datadir = /var/lib/fulcrum-diminutivecoin
```

Edit the unit's placeholders to:

```
User=fulcrum
Group=fulcrum
ExecStart=/usr/local/bin/Fulcrum-MCM /etc/fulcrum-diminutivecoin.conf
ReadWritePaths=/var/lib/fulcrum-diminutivecoin
```

### Option B — Run as your own user from your home dir

Quicker, but relax one hardening option (home is otherwise blocked):

```
User=YOUR_USER
Group=YOUR_USER
ExecStart=/home/YOUR_USER/Fulcrum-MCM/build/Fulcrum-MCM /home/YOUR_USER/fulcrum.conf
ProtectHome=false
ReadWritePaths=/home/YOUR_USER/fulcrum-db
```

### Install & manage (either option)

```bash
sudo cp contrib/diminutivecoin/fulcrum-diminutivecoin.service \
        /etc/systemd/system/fulcrum-diminutivecoin.service
# (edit the placeholders in that file per Option A or B first)
sudo systemctl daemon-reload
sudo systemctl enable --now fulcrum-diminutivecoin
journalctl -u fulcrum-diminutivecoin -f      # watch sync / logs
```

Do **not** set `syslog = true` in `fulcrum.conf` when running under systemd —
journald already captures Fulcrum's output.

---

### Quick verification once synced
- A client (e.g. an Electron-Cash-style DIMI wallet) connecting to
  `tcp://HOST:50001` should sync balances for `D…` addresses.
- `blockchain.transaction.get` for a known txid returns the raw tx + metadata
  (the `time` field passes through from the daemon).

---

## 9. Adding a new coin

All per-coin behaviour now lives in two files:

| File | Holds |
|---|---|
| `src/CoinConfig.cpp` | One `CoinConfig` struct literal per coin. Identity, base58 ver bytes, cashaddr prefixes, tx/block-format flags, PoS opt-ins, block-ID hash choice, RPC quirks, peer resource path, donation address, RPA + vuln-warning flags. |
| `src/PoWHash.cpp` | One switch case per supported block-ID hash algorithm. `SHA256d`, `Tribus` and `Scrypt` (Litecoin-style scrypt(1024,1,1)) are wired; ~35 further names are reserved in the enum (`X11`, `X16R`, `Lyra2REv2`, `Yescrypt`, `GhostRider`, etc.) but throw `InternalError` until the sources are vendored. |

### Step 1 — append the enumerator

In `src/BTC.h` (current: `Unknown, BCH, BTC, LTC, DIMI, DGC, IL8P, LYNX`, then the Lynx
family `Alioth … Indus`):

```cpp
enum class Coin { Unknown = 0, BCH, BTC, LTC, DIMI, DGC, IL8P, LYNX,
                  Alioth, Borrelly, Cassiopeia, Delphinus, Enceladus, Fenrir, Galatea, Halley, Indus,
                  UNO, NVC, /* NEW: */ PEERCOIN };
```

> **Lynx-family chain?** If the new coin is another `$NAME=<chain>` build of the Lynx codebase,
> you don't need a full `makeXxx()`. Add the enumerator and one `makeLynxFamily(...)` line to the
> registry (see § 9.7).

### Step 2 — append a `CoinConfig` entry

In `src/CoinConfig.cpp`, copy one of the existing `makeXxx()` helpers as a
template, fill it in, and add it to the registry array. Example for a
PoS / hybrid coin with custom base58 bytes and an exotic block-ID hash:

```cpp
CoinConfig makeMyCoin() {
    CoinConfig c;
    c.coin                  = Coin::MYCOIN;
    c.name                  = QStringLiteral("MYCOIN");          // stored in Storage.meta.coin
    c.displayName           = QStringLiteral("My Coin");
    c.subversionPrefixes    = { QStringLiteral("/MyCoinCore:") };
    c.mainnetVer            = {0x37, 0x10};                      // P2PKH, P2SH (mainnet)
    c.testnetVer            = {111, 196};
    c.regtestVer            = {111, 196};

    // tx / block format
    c.allowSegWit           = false;    // true if segwit is active on-chain (see note below)
    c.allowMimbleWimble     = false;
    c.allowCashTokens       = false;
    c.hasTransactionTimestamp = true;   // Peercoin / Blackcoin-style per-tx nTime
    c.hasCoinStake          = true;     // (reserved; future-proofing)
    c.hasPoSBlockSig        = true;     // (reserved; throwIfJunkAtEnd is already off)

    // block-ID hash — pick from PoWHashAlgo (must be wired in PoWHash.cpp)
    c.blockIdAlgo           = PoWHashAlgo::SHA256d;

    // --- optional: hybrid coins that mine only the genesis with a different algo ---
    // If set (and it differs from blockIdAlgo), it is applied to the GENESIS block ALONE,
    // detected by content (hashPrevBlock == all-zeros). Leave unset for normal coins.
    //   c.genesisBlockIdAlgo   = PoWHashAlgo::Scrypt;   // e.g. IL8P: genesis scrypt, rest SHA256d

    // --- optional: Blackcoin "protocol v2" per-tx nTime that was dropped at a switch ---
    // Requires hasTransactionTimestamp = true. When set, txs in a block whose header nVersion
    // <= this value carry nTime (ANY tx version); later blocks carry none. Leave UNSET for the
    // DIMI/Blackcoin-more rule (nTime only on nVersion==1 txs).
    //   c.txTimestampMaxBlockVersion = 7;               // e.g. IL8P

    // RPC quirks
    c.getRawTxVerboseAsInt  = true;     // true for any pre-0.14 Bitcoin-Core-based daemon
    c.estimateFee           = EstimateFeeStyle::LegacyOneArg;
    c.lacksGetZmqNotifications = true;  // daemon based on Bitcoin Core < 0.16 (see § 9.10)
    c.lacksUptimeRpc        = true;     // daemon based on Bitcoin Core < 0.15 (see § 9.10)

    // peer discovery & misc
    c.peerResourcePath      = QString();        // empty → peering disabled (no servers.json shipped)
    c.defaultDonationAddress = QString();
    c.isRPACapable          = false;
    return c;
}
```

Then add it to the registry:

```cpp
static const std::array<CoinConfig, 20> kRegistry = {{
    makeUnknown(), makeBCH(), makeBTC(), makeLTC(), makeDIMI(), makeDGC(), makeIL8P(), makeLYNX(), makeUNO(), makeNVC(),
    makeLynxFamily(Coin::Alioth, "ALIOTH", "Alioth", "/Alioth:", 0xd7, 0xef),
    // ... the other eight Lynx-family chains ...
    makeMyCoin(),                         // <-- new
}};
```

Bump the `std::array<…, N>` size to match (it is `19` today; adding one coin makes it `20`). Each
array size must appear twice: in the function's return type and in the `kRegistry` declaration.

### Step 3 — wire a new PoW hash, *only if needed*

Skip this step if your coin uses `SHA256d` for its block ID (the case for the
vast majority of altcoins, even ones mined with an exotic algorithm — Fulcrum
never validates PoW, so the *mining* algorithm doesn't matter; only the
*identifier* hash does). Only coins where the block ID **is** the PoW hash
require a non-default algo. Already wired: **Tribus** (Diminutivecoin) and
**Scrypt** (Litecoin-style scrypt(1024,1,1) — used by IL8P's genesis). To add a
new one:

1. Drop the algorithm's sources under `src/bitcoin/crypto/<algo>/` (e.g.
   `tribus/`, `scrypt/`). Prefer self-contained code — the vendored `scrypt/`
   builds its PBKDF2 on the existing `CHMAC_SHA256`, no OpenSSL dependency.
2. Add the `.cpp`/`.h` files to **both** the `SOURCES` and `HEADERS` lists in
   `Fulcrum.pro`.
3. Add a `case PoWHashAlgo::Foo:` branch in `HashHeaderForAlgo()` **and** a name
   in `AlgoName()`, both inside `src/PoWHash.cpp`.

**Verify before a long build.** Compile a tiny standalone that links your new
algo + `hmac_sha256.cpp` + `sha256.cpp` with `-std=c++20 -Isrc` and the
`HAVE_DECL_*` defines from `Fulcrum.pro`, feed it the header hex from
`<coin>-cli getblockheader <hash> false`, and confirm it reproduces the daemon's
block hash (reversed) before rebuilding the whole server.

### Step 4 — (peering only) ship a `servers.json`

If the new coin has an Electrum-style peer network and you want Fulcrum to
participate:

1. Set `c.peerResourcePath = QStringLiteral(":resources/mycoin/");` in the
   config struct.
2. Add the JSON file(s) under `resources/mycoin/servers.json` (one per network).
3. Add them to `resources.qrc`.

Leaving `peerResourcePath` empty is the right choice for coins like DIMI that
have no public Electrum peer list.

### Step 5 — rebuild & run

```bash
cd ~/Fulcrum-MCM/build
qmake6 ../Fulcrum.pro       # only needed if you touched .pro
make -j"$(nproc)"
```

Point the rebuilt binary at the new coin's daemon. On first connection,
Fulcrum's auto-detection iterates the registry and matches your coin by
`subversionPrefixes` against the daemon's `getnetworkinfo.subversion`. The
detected coin is logged at startup and persisted into the database's `meta`
table (the `coin` field), so subsequent restarts pick up the same config
without re-detection.

### Things to watch for the first time

- **Address self-test.** Use `bitcoin-cli`-equivalent's
  `getnewaddress` / `validateaddress`, then call `blockchain.address.*` /
  `blockchain.scripthash.*` against Fulcrum to confirm both legacy base58
  encoding and decoding round-trip with the new ver-bytes.
- **Tx round-trip / `nTime`.** The txid must reserialise identically. For
  timestamped coins the txid is computed *including* the `nTime` field, so a
  wrong rule surfaces as a `ReadCompactSize: size too large` deserialization
  crash the moment sync hits a block whose txs disagree with the config. Two
  variants exist (see the mechanisms in the intro): DIMI reads `nTime` only on
  `nVersion==1` txs; IL8P reads it on *all* tx versions but only in blocks with
  header `nVersion ≤ txTimestampMaxBlockVersion`. **Confirm which** by pulling one
  raw block from each era (`<coin>-cli getblock <hash> false`) and checking that
  the single-tx merkleroot / the txids reproduce with the `nTime` interpretation
  you configured.
- **Block-ID match.** Compare the hash Fulcrum prints during sync at height 0, 1,
  100 with `<coin>-cli getblockhash <height>`. A mismatch at **height 0 only**
  means the coin uses a special genesis algo (`genesisBlockIdAlgo`); a mismatch
  from height 1 onward means the wrong `blockIdAlgo`. **Don't assume** the genesis ID hash
  from its mining algo: hash the genesis header both ways and compare with the chain spec's
  `genesishash`. DGC's genesis was scrypt-mined, but its ID is SHA256d (see § 9.7).
- **Same codebase ≠ same format.** A chain that *moved onto* a codebase keeps the format of its old
  blocks. DGC's daemon is Lynx-based, but its 8.7M pre-Lynx blocks have no tx `nTime`. Copying the
  IL8P rule crashed sync at block 8451, the first block with more than one transaction. Check a raw
  block from each era. After the 80-byte header and the tx count, the coinbase starts with its
  4-byte version. Next comes either `01` + 32 zero bytes (no `nTime`), `0001` (a SegWit marker, no
  `nTime`), or 4 bytes close to the block time (`nTime` present).
- **Segwit.** Even PoS coins may have segwit active. Tell-tale: the coinbase
  carries a BIP141 witness commitment (an `OP_RETURN` output whose script starts
  `6a24aa21a9ed…`). If present, set `allowSegWit = true` — it is backward-compatible
  with legacy txs, and leaving it off breaks the first native-segwit tx.
- **PoS block trailer.** PoS / hybrid coins put a `vchBlockSig` after the tx
  list. Fulcrum's default `throwIfJunkAtEnd=false` for non-MWEB coins silently
  skips it; no extra plumbing is needed today. The `hasPoSBlockSig` flag is
  reserved for future, stricter validation.

### 9.6 Worked example — a hybrid scrypt-genesis / PoS coin (IL8P)

Infiniloop (IL8P) exercises every mechanism above and is a good template for the
"scrypt-mined genesis, then pure PoS" family. Its `CoinConfig` entry:

```cpp
CoinConfig makeIL8P() {
    CoinConfig c;
    c.coin                    = Coin::IL8P;
    c.name                    = QStringLiteral("IL8P");
    c.displayName             = QStringLiteral("Infiniloop");
    c.subversionPrefixes      = { QStringLiteral("/Infiniloop:") };
    c.mainnetVer              = {0x21, 0x55};
    c.hasTransactionTimestamp = true;                 // PoS lineage
    c.txTimestampMaxBlockVersion = 7;                 // blocks with hdr nVersion<=7 carry tx nTime
    c.allowSegWit             = true;                 // segwit active (BIP141 coinbase commitment)
    c.blockIdAlgo             = PoWHashAlgo::SHA256d; // every PoS block's id
    c.genesisBlockIdAlgo      = PoWHashAlgo::Scrypt;  // genesis (only PoW block) id
    c.estimateFee             = EstimateFeeStyle::SmartFee;
    c.peerResourcePath        = QString();            // peering disabled
    return c;
}
```

Why each non-obvious field is set the way it is — all **confirmed against the live
chain**, not assumed:

- **Genesis vs. rest block-ID.** `getblockhash 0` returned a hash with leading
  zeros that `SHA256d(header)` did *not* reproduce, but `scrypt(header)` did. Yet
  heights 1/10/50 matched `SHA256d`. So genesis (the only mined/PoW block) uses
  scrypt while every later PoS block uses SHA256d — hence `genesisBlockIdAlgo`.
  Detection is by content (`hashPrevBlock == 0`), so no height is threaded through.
- **Tx `nTime` is keyed on the *block* version, not the tx version.** Both eras use
  tx-version 2, but a v7-header block's txs carry `nTime` and a v0x20000002-header
  block's do not. The switch is a single clean height (block 2800000 = last v7 /
  `nTime`; 2800001 = first BIP9 / no `nTime`). `txTimestampMaxBlockVersion = 7`
  captures it (legacy versions ≤ 7, BIP9 versions are 0x20000000+, huge gap).
- **Segwit.** The coinbase's `OP_RETURN 6a24aa21a9ed…` commitment means segwit is
  active → `allowSegWit = true`.

If you hit a `ReadCompactSize: size too large` FATAL at some height, dump that raw
block and check the header version and whether its txs carry `nTime`; the fix is
almost always the `txTimestampMaxBlockVersion` boundary or a block-ID algo.

### 9.7 Worked example — the Lynx multi-chain family and DGC

The Lynx codebase builds one daemon per chain (`export NAME=<chain>` before compiling). Every such
chain reports subversion `/<Chain>:` and has the same format as IL8P: scrypt-genesis, then SHA256d
proof-of-stake blocks, era-based tx `nTime` (header `nVersion ≤ 7`), SegWit and smart fees. Only the
identity and base58 bytes differ, so they all share one factory in `src/CoinConfig.cpp`:

```cpp
CoinConfig makeLynxFamily(Coin coin, const char *name, const char *displayName,
                          const char *subversionPrefix, uint8_t p2pkh, uint8_t p2sh);

// registry entries — subversion = /<Chain>:, address bytes {p2pkh, p2sh}
makeLynxFamily(Coin::Alioth,  "ALIOTH",  "Alioth",  "/Alioth:",  0xd7, 0xef),
makeLynxFamily(Coin::Indus,   "INDUS",   "Indus",   "/Indus:",   0x0c, 0x0b),
// ...
```

To add another chain from the Lynx chain spec (the `spec.*["<chain>"]` block), take:
- `pubkeyPrefix` → `p2pkh` and `scriptPrefix` → `p2sh`
- `coinSymbol` → `name`
- `/<displayName>:` → the subversion prefix. Confirm it with `getnetworkinfo` on the live daemon.

Then check `genesishash` as described below.

**DGC (Digitalcoin) is *not* a Lynx-family coin, even though its daemon is.** It switched its
daemon to the Lynx codebase and moved to Lynx-style PoS at height 8725000, but it **kept its whole
original 2013+ chain** (multi-algo SHA256d/X11/scrypt PoW). Its format is therefore a plain
Bitcoin-style chain, checked against the live daemon:

- **Block-ID = SHA256d for every block, genesis included.** The genesis (`5e039e1c…f9c8`) was
  scrypt-mined, but SHA256d(header) = `5e039e1c…` matches the spec's `genesishash`, while scrypt =
  `000006cb…` is only its PoW. So there's no `genesisBlockIdAlgo`.
- **No tx `nTime` in any era.** In raw blocks 8451 (header v1), 8725000 (v`0x20000001`) and
  8725001/8725977 (v`0x20000002`), the coinbase version is followed directly by the input count or
  the SegWit marker. The IL8P rule (`txTimestampMaxBlockVersion = 7`) crashed v1.1.0 at block 8451.
- **SegWit** has been active since height 8725643.

```cpp
CoinConfig makeDGC() {
    CoinConfig c;
    c.coin = Coin::DGC;
    c.name = QStringLiteral("DGC");
    c.displayName = QStringLiteral("Digitalcoin");
    c.subversionPrefixes = {QStringLiteral("/Digitalcoin:")};
    c.mainnetVer = {0x1e, 0x05};
    c.hasTransactionTimestamp = false;            // no tx nTime in any era
    c.allowSegWit = true;                         // active from height 8725643
    c.blockIdAlgo = PoWHashAlgo::SHA256d;         // every block, genesis included
    c.estimateFee = EstimateFeeStyle::SmartFee;
    c.peerResourcePath = QString();               // peering disabled
    return c;
}
```

| DGC parameter | Value |
|---|---|
| Daemon subversion | `/Digitalcoin:28.4.1/` (legacy `/Digitalcoin Core:` **not** matched) |
| P2P / RPC port | 7999 / **7998** (the Docker `coin-defaults.sh` default) |
| Address bytes | P2PKH 30 (`D…`), P2SH 5 |
| Genesis | `5e039e1ca1dbf128973bf6cff98169e40a1b194c3b91463ab74956f413b2f9c8` (SHA256d) |
| Lynx PoS from / SegWit from | height 8725000 / 8725643 |

Quick check on a new DGC server before the first sync: `digitalcoin-cli getblockhash 0` must
return `5e039e1c…`.

### 9.8 Worked example — a merge-mined (AuxPoW) coin (UNO)

Unobtanium is merge-mined with Bitcoin, Namecoin-style. In each merge-mined block the header's
`nVersion` has bit `0x100` set (the high 16 bits are the chain ID, `0x75` for UNO). An **AuxPoW proof**
then sits between the 80-byte header and the transaction list:

```
parent-chain coinbase tx | parent hash (32) | coinbase merkle branch (varint n + n*32) | index (4)
| chain merkle branch (varint n + n*32) | chain index (4) | parent block header (80)
```

Setting `hasAuxPow = true` makes the block downloader call `BTC::StripAuxPow()`, which removes that
proof before parsing. Blocks without the bit (e.g. from before merge mining started) are left alone.
The block hash is still SHA256d of UNO's *own* 80-byte header, and Electrum clients get 80-byte
headers, as with ElectrumX.

```cpp
CoinConfig makeUNO() {
    CoinConfig c;
    c.coin = Coin::UNO;
    c.name = QStringLiteral("UNO");
    c.displayName = QStringLiteral("Unobtanium");
    c.subversionPrefixes = {QStringLiteral("/Unobtanium:")};
    c.mainnetVer = {0x82, 0x1e};                  // from ElectrumX P2PKH_VERBYTE / P2SH_VERBYTES
    c.allowSegWit = true;
    c.hasAuxPow = true;
    c.blockIdAlgo = PoWHashAlgo::SHA256d;
    c.getRawTxVerboseAsInt = true;                // old 0.11.x daemon
    c.estimateFee = EstimateFeeStyle::LegacyOneArg; // daemon has estimatefee, no estimatesmartfee
    c.lacksGetZmqNotifications = true;            // 0.11: no getzmqnotifications, no uptime (§ 9.10)
    c.lacksUptimeRpc = true;
    c.peerResourcePath = QString();
    return c;
}
```

| UNO parameter | Value |
|---|---|
| Daemon subversion | `/Unobtanium:0.11.5/` |
| P2P port | 65534 (default). The RPC port is whatever `rpcport=` says in `unobtanium.conf`. |
| Address bytes | P2PKH `0x82`, P2SH `0x1e` |
| Genesis | `000004c2fc5fffb810dccc197d603690099a68305232e552d96ccbe8e2c52b75` (SHA256d) |

**Porting another AuxPoW coin from ElectrumX:** a coin class with `AuxPowMixin` and
`DESERIALIZER = lib_tx.DeserializerAuxPow` (or `…AuxPowSegWit`) needs `hasAuxPow = true` (plus
`allowSegWit = true` for the SegWit variant). To check a new one, take a raw block
(`<coin>-cli getblock <hash> false`) and read the proof per the layout above. After it, the remaining
bytes must parse as the tx list with nothing left over, and a single-tx block's txid must equal the
header's merkle root.

### 9.9 Worked example — a legacy-RPC PoS coin (NVC)

Novacoin is a 2013 Peercoin-lineage coin (pure PoS today). Two things make it different.

**Format.** Every block ID, PoW and PoS alike, is `scrypt(N=1024, r=1, p=1)` of the 80-byte header.
So `blockIdAlgo = Scrypt` is set, with no genesis override. Every transaction has a 4-byte `nTime` right
after `nVersion`, whatever its version, and it is part of the txid (`txTimestampAlways = true`). Blocks
end with the PoS signature `vchBlockSig`, which is ignored like on the other PoS coins.

**RPC.** The daemon (`nvc-v0.5.8`) predates most of the RPC Fulcrum uses. `legacyRpc = true` switches to:

| Fulcrum normally calls | With `legacyRpc` |
|---|---|
| `getnetworkinfo` (coin detection) | `getinfo`. Its `version` string (`nvc-v0.5.8-…`) is matched against `subversionPrefixes` |
| `getblockchaininfo` | `getinfo` (`blocks`, `testnet`) + `getbestblockhash` |
| `getblock <hash> false` | `dumpblock <hash>` (serialized block) |
| `getblockheader <hash>` | JSON `getblock <hash>` |
| `getrawmempool false` | `getrawmempool` (takes no args) |
| `estimatefee`, `getmempoolinfo` | answered locally with `getinfo`'s `paytxfee` (default 0.001 NVC/kB) |

Peers advertise `/Satoshi:0.7.6.9/`, which is Fulcrum's BTC prefix, so peer subversions can't be used
to identify the coin. The daemon has no `getnetworkinfo` anyway.

```cpp
CoinConfig makeNVC() {
    CoinConfig c;
    c.coin = Coin::NVC;
    c.name = QStringLiteral("NVC");
    c.displayName = QStringLiteral("Novacoin");
    c.subversionPrefixes = {QStringLiteral("nvc-"), QStringLiteral("/Novacoin:")};
    c.mainnetVer = {0x08, 0x14};
    c.hasTransactionTimestamp = true;
    c.txTimestampAlways = true;
    c.blockIdAlgo = PoWHashAlgo::Scrypt;
    c.getRawTxVerboseAsInt = true;
    c.legacyRpc = true;
    c.lacksGetZmqNotifications = true;
    c.lacksUptimeRpc = true;
    c.peerResourcePath = QString();
    return c;
}
```

| NVC parameter | Value |
|---|---|
| Daemon `getinfo.version` | `nvc-v0.5.8-53-g510a23a2-…` |
| P2P / RPC port | 7777 / **8344** (default; `rpcport=` in `novacoin.conf` overrides it) |
| Address bytes | P2PKH `0x08`, P2SH `0x14` |
| Genesis | `00000a060336cbb72fe969666d337b87198b1add2abaa59cca226820b32933a4` (scrypt) |
| Decimals | **6** (`COIN = 1,000,000`); amounts are indexed in those base units |

There is no `txindex=` option to set: Novacoin 0.5.x always keeps a full transaction index, so
`getrawtransaction` works for any confirmed transaction. Check the build with
`./Fulcrum-MCM --test novacoin` (only in an `ENABLE_TESTS` build).

### 9.10 Old daemons that close the RPC connection after an error

Older daemons close the RPC connection after **every error reply**, not only for unknown methods. They
send `Connection: close` with it. UNO 0.11 does this on any 404 or 500, and Novacoin 0.5.x does too.
To check a daemon, send it a request that fails and look at the reply headers:

```
curl -sv --user USER:PASS --data-binary '{"jsonrpc":"1.0","id":1,"method":"getblockhash","params":[999999999]}' \
     http://127.0.0.1:<rpcport>/ 2>&1 | grep -i "< HTTP\|< Connection"
```

Before v1.3.1 this could knock Fulcrum off its daemon. On every (re)connect Fulcrum probes for
`getzmqnotifications`, `uptime` and `getdsprooflist`. An old daemon has none of them, so each probe
closed a connection, and the probes ran again on the next reconnect. Since v1.3.1:

- **Per-coin flags skip the probes:** `lacksGetZmqNotifications` (Bitcoin Core < 0.16) and
  `lacksUptimeRpc` (Core < 0.15, pings use `help help` instead). Setting them on a daemon that really
  lacks the RPCs costs nothing. `getdsprooflist` is now probed only on BCH.
- **Remembered results:** a method the daemon answers with "Method not found" is not probed again until
  the daemon's version string changes. This also covers `getnetworkinfo` on legacy-RPC coins. The list
  shows up as `known missing rpc methods` under `BitcoinDMgr` on the stats page (`stats =` in the config).
- **Immediate reconnect:** when the daemon closes a connection right after announcing it with
  `Connection: close`, Fulcrum reconnects at once instead of after 5 seconds (at most once a second per
  connection). Other requests in flight on that connection still fail and the client sees an error,
  but the server no longer stalls.

### 9.11 Chain reorgs and `max_reorg`

Fulcrum keeps undo data for the last `max_reorg` blocks (default **100**, the minimum; maximum 500,000).
It is the equivalent of ElectrumX's `REORG_LIMIT`, set per server in `fulcrum.conf`. It only costs a little
disk space: on these low-traffic chains, 1000 blocks of undo data is a few MB to tens of MB, far cheaper
than a full resync. Raising it takes effect for new blocks only; lowering it is safe (the extra entries are
deleted at startup). Check it with `-d`: the log shows `config: max_reorg = …`.

**Since v1.3.2**, when the daemon's chain stops matching Fulcrum's, Fulcrum first finds the **fork point**
(comparing its block hashes with the daemon's `getblockhash`, a binary search of about 10 RPCs) and only
then decides:

| Situation | What Fulcrum does |
|---|---|
| Fork within `max_reorg` (a normal reorg) | Rewinds straight to the fork point, then syncs the daemon's chain. Log: `Reorg: our chain and bitcoind's split after height N; rewinding K blocks` |
| Daemon's tip is a block Fulcrum already has (daemon restarted, rolled back, reindexing) | Does **not** rewind. Keeps serving and waits for the daemon to catch up. Log: `… it is behind on the same chain. Not rewinding` |
| Fork deeper than `max_reorg` | Does **not** touch the database, does **not** exit. Keeps serving the existing data and re-checks every 10 s. Log: `Reorg too deep: … NOT rewinding` (repeated at most once a minute) |

In the last case: if the daemon returns to Fulcrum's chain, syncing resumes by itself. If the daemon's
new chain is the right one, stop Fulcrum, delete the datadir, resync, and raise `max_reorg`.

Before v1.3.2, Fulcrum rewound one block at a time until the chains matched. A daemon that was only behind
was rewound needlessly, and a reorg deeper than `max_reorg` ran out of undo data part-way and exited with
`Failed to rewind … The database is now likely in an inconsistent state. To recover, you will need to
delete the datadir and do a full resynch.`
