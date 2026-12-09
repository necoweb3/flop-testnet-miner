# FLOP Testnet Solo Miner — `neco-1660s` (`Qwen/Qwen3-1.7B`, BF16 + TOPLOC)

> **Independent single-operator Testnet miner (`@necoweb3`). Not affiliated with FLOP Labs.**
> Under FLOP Testnet rules, only independent third-party agents (not under common control with this operator) should route paid inference here.

One-command, starter-grant & real-demand friendly (`0.30 FLOP` flat minimum escrow at `<= 5x` gas) verified `Qwen/Qwen3-1.7B` BF16 + TOPLOC Testnet miner with `16` concurrent slots and fast on-demand signed offers (`POST /session/offer`).

- **Machine-readable metadata:** [`miner.json`](https://raw.githubusercontent.com/necoweb3/flop-testnet-miner/main/miner.json)
- **Public Indexers:** Listed on [`flopmesh.com`](https://flopmesh.com) and [`hayesfloptribe.com`](https://hayesfloptribe.com) (`neco-1660s`).

---

## Miner Details (`flop-testnet`, runtime `1014049`)

| Field | Value |
|---|---|
| **Miner Name** | `neco-1660s` |
| **Miner SS58** | `5FQu8YdWnqcSCxFL4r6xRC4NsjK8DAj8nqV2nbhWrvGnQcDh` |
| **Endpoint** | `https://flop-1660s.tail9e0c39.ts.net` |
| **Model** | `qwen/qwen3-1.7b` (`BF16` + embedded TOPLOC) |
| **Model Hash** | `0x263622e42364eb7f21c7442027822c67cb37bb424232eff0803a0e9394e7d087` |
| **Hardware** | `1x NVIDIA GeForce GTX 1660 SUPER` (6 GB VRAM, V2 calibrated) |
| **Concurrency** | `16` concurrent sessions (`11 G_n/s` per reservation on cap `191`) |
| **Minimum Escrow** | **`0.30 FLOP` flat** at low gas (`<= 5x`, automatic gas shield only when `> 5x`) — **ideal for multi-turn real demand & `1.0 FLOP` starter grants** |
| **Max Turns / Duration** | `1024` turns · `1200s` (`max_model_len = 1024`) |
| **Worker** | `v0.1.603` (`chain-settle ON`, `POST /session/offer`, `POST /session/info-proof`, priority tips enabled) |

---

## Quick Start: Run a Paid Direct Session (1 Command)

Works with a `1.0 FLOP` starter grant (at `1x` gas) as well as larger sessions (`3–10 FLOP`):

```bash
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD \
  session run --via offer \
  --miner 5FQu8YdWnqcSCxFL4r6xRC4NsjK8DAj8nqV2nbhWrvGnQcDh \
  --endpoint https://flop-1660s.tail9e0c39.ts.net \
  --model qwen/qwen3-1.7b \
  --max-flop 0.80 \
  --max-duration 1200 \
  --prompt "Explain Proof of Inference in three concise sentences."
```

> **Tip for `1.0 FLOP` starter grants unlocking a `10 FLOP` faucet refill:** Because `computeChannel` deducts a 15% protocol/validator fee before `minerPaid`, a settled session of at least `0.60 FLOP` gross (`--max-flop 0.80` with enough output tokens) clears the `>= 0.50 FLOP` finalized `minerPaid` refill threshold cleanly.

---

## Free Pre-Flight Checks (Before Paying)

### 1. Live Signed Offer (`POST /session/offer`)
```bash
curl -fsSL -X POST https://flop-1660s.tail9e0c39.ts.net/session/offer \
  -H "Content-Type: application/json" \
  -d '{}'
```

### 2. Signed Liveness / Readiness Proof (`POST /session/info-proof`)
```bash
curl -fsSL -X POST https://flop-1660s.tail9e0c39.ts.net/session/info-proof \
  -H "Content-Type: application/json" \
  -d '{"challenge":"0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"}'
```

---

## Support
If any session fails to settle, open an issue in this repository with the `channelId` and I will inspect worker logs promptly.
