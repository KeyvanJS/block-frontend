---
name: api
description: >-
  BSV Block Explorer API reference. Use when building or modifying frontend code that fetches data
  from the backend API, implementing new pages/components, fixing API integration bugs, handling
  pagination, formatting BSV values, or linking between block/tx/address views.
argument-hint: [endpoint-or-topic]
allowed-tools: Read Grep Glob
---

# BSV Block Explorer API Reference

Base URL: `http://localhost:8000`

All endpoints return JSON. All responses use `Content-Type: application/json`. The API is read-only (GET requests only). CORS is enabled for all origins.

## Units and Conventions

- **BSV values in transaction endpoints** (`/api/tx/*`, `/api/block/*/txs`) are in **BSV** (decimal, e.g. `50.0` = 50 BSV).
- **BSV values in address endpoints** (`/api/address/*`) are in **satoshis** (integer, e.g. `2191747703` = 21.91747703 BSV). Divide by 100,000,000 to convert to BSV.
- **Block hashes** are 64-character lowercase hex strings, typically starting with leading zeros.
- **Transaction IDs (txid)** are 64-character lowercase hex strings.
- **Addresses** are base58check-encoded strings starting with `1` (P2PKH) or `3` (P2SH), typically 25-34 characters.
- **Timestamps** (`time`, `blocktime`, `mediantime`) are Unix epoch seconds.
- **Height** values of `-1` or `0` in transaction history indicate unconfirmed (mempool) transactions. Positive values are confirmed block heights.

---

## Endpoints

When `$ARGUMENTS` references a specific endpoint or topic, focus on that section. Otherwise, use the full reference as context for the task at hand.

### 1. GET /api/status

Returns current chain state and mempool statistics.

**Parameters:** None

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `chain` | string | Network name. Always `"main"` on mainnet |
| `blocks` | int | Current block height |
| `headers` | int | Number of validated headers. Equal to `blocks` when fully synced |
| `bestblockhash` | string | Hash of the most recent block |
| `difficulty` | float | Current mining difficulty |
| `mediantime` | int | Median time of the last 11 blocks (Unix timestamp) |
| `chainwork` | string | Total cumulative work in the chain (hex) |
| `mempool.size` | int | Number of transactions in the mempool |
| `mempool.bytes` | int | Total size of mempool transactions in bytes |
| `mempool.maxmempool` | int | Maximum mempool size in bytes |
| `mempool.mempoolminfee` | float | Minimum fee rate (BSV/kB) for mempool acceptance |

---

### 2. GET /api/blocks

Returns a list of the most recent block headers, starting from the chain tip.

**Query Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `limit` | int | 10 | 1 | 50 | Number of recent blocks to return |

**Response:** Array of block header objects (same schema as `/api/block/{id}`), ordered newest first.

- The first element is always the current chain tip.
- `nextblockhash` is `null` for the most recent block.

---

### 3. GET /api/block/{hash_or_height}

Returns a single block header. Does NOT include transactions (use `/api/block/{id}/txs` for that).

**Path:** `hash_or_height` is either a block height as digits (e.g. `"100000"`) or a 64-character hex block hash.

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `hash` | string | 64-char hex block hash |
| `height` | int | Block height (0 = genesis) |
| `version` | int | Block version |
| `time` | int | Block timestamp (Unix seconds). Set by the miner, not guaranteed accurate |
| `mediantime` | int | Median of the previous 11 block timestamps. More reliable than `time` |
| `nonce` | int | Mining nonce |
| `bits` | string | Compact difficulty target (hex) |
| `difficulty` | float | Mining difficulty as a float |
| `size` | int | Block size in bytes. BSV blocks can be very large (up to multiple GB) |
| `num_tx` | int | Number of transactions in the block |
| `previousblockhash` | string or null | Hash of the previous block. `null` only for genesis block |
| `nextblockhash` | string or null | Hash of the next block. `null` if this is the chain tip |
| `confirmations` | int | Number of blocks after this one (1 = chain tip) |
| `merkleroot` | string | Merkle root of all transactions in the block |

**Errors:** 400 for invalid format, 404 if not found.

---

### 4. GET /api/block/{hash_or_height}/txs

Returns a paginated list of transaction summaries for a block.

**Path:** `hash_or_height` is block height (digits) or 64-char hex block hash.

**Query Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `offset` | int | 0 | 0 | - | Skip this many transactions from the start |
| `limit` | int | 25 | 1 | 50 | Number of transactions to return |

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `block_hash` | string | The block's hash |
| `block_height` | int | The block's height |
| `total_txs` | int | Total number of transactions in the block. Use for pagination math |
| `offset` | int | The offset used for this request |
| `limit` | int | The limit used for this request |
| `transactions[].txid` | string | Transaction ID |
| `transactions[].size` | int | Transaction size in bytes |
| `transactions[].vin_count` | int | Number of inputs |
| `transactions[].vout_count` | int | Number of outputs |
| `transactions[].total_output_value` | float | Sum of all output values in BSV |
| `transactions[].is_coinbase` | bool | `true` for the first transaction in every block (miner reward) |

**Pagination (offset/limit):**
```
page 1: offset=0, limit=50
page 2: offset=50, limit=50
has_more: offset + limit < total_txs
```

- The first transaction (offset=0) is always the coinbase transaction.
- BSV blocks can contain 40,000+ transactions. Always paginate.

---

### 5. GET /api/tx/{txid}

Returns a fully decoded transaction with inputs and outputs.

**Path:** `txid` is a 64-character hex transaction ID.

**Top-level response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `txid` | string | Transaction ID |
| `hash` | string | Transaction hash (same as txid for non-segwit) |
| `version` | int | Transaction version |
| `size` | int | Transaction size in bytes |
| `locktime` | int | Lock time |
| `vin` | array | Inputs (see below) |
| `vout` | array | Outputs (see below) |
| `blockhash` | string or null | Block containing this tx. `null` if unconfirmed |
| `blockheight` | int or null | Block height. `null` if unconfirmed |
| `confirmations` | int | Number of confirmations. `0` if unconfirmed |
| `time` | int or null | Block timestamp. `null` if unconfirmed |
| `blocktime` | int or null | Same as `time` |
| `is_coinbase` | bool | `true` if coinbase (miner reward) transaction |
| `inputs_enriched` | bool | `true` if input `value` and `address` are populated |
| `total_input_value` | float or null | Sum of all input values in BSV. `null` if coinbase or not enriched |
| `total_output_value` | float | Sum of all output values in BSV |
| `fee` | float or null | Fee in BSV. `null` if coinbase or not enriched |

**Input fields (`vin[]`):**

| Field | Type | Description |
|-------|------|-------------|
| `txid` | string or null | Txid of the output being spent. `null` for coinbase |
| `vout` | int or null | Output index being spent. `null` for coinbase |
| `coinbase` | string or null | Coinbase data (hex). Only for coinbase tx |
| `sequence` | int | Sequence number |
| `value` | float or null | BSV value of the input. `null` if coinbase or not enriched |
| `address` | string or null | Address of the input. `null` if coinbase or not enriched |

**Output fields (`vout[]`):**

| Field | Type | Description |
|-------|------|-------------|
| `value` | float | Output value in BSV |
| `n` | int | Output index (0-based) |
| `script_type` | string or null | `"pubkeyhash"`, `"scripthash"`, `"pubkey"`, `"multisig"`, `"nulldata"` (OP_RETURN), or `"nonstandard"` |
| `addresses` | array of string | Addresses for this output. Usually 1. Can be empty for `nulldata`/`nonstandard` |
| `script_hex` | string | Raw output script in hex |

**Input enrichment:** Inputs are enriched (value/address populated) for transactions with 20 or fewer inputs. When `inputs_enriched` is `false`, `total_input_value` and `fee` are also `null`.

**Errors:** 400 for invalid txid format, 404 if not found.

---

### 6. GET /api/address/{address}

Returns an address summary: balance and transaction count.

**Path:** `address` is a Bitcoin address starting with `1` (P2PKH) or `3` (P2SH).

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | The queried address |
| `balance_confirmed` | int | Confirmed balance in **satoshis** |
| `balance_unconfirmed` | int | Unconfirmed balance in **satoshis**. Can be negative |
| `balance_total` | int | `confirmed + unconfirmed` in **satoshis** |
| `tx_count` | int | Total transactions involving this address |
| `tx_count_exact` | bool | `false` = fast approximate count (may overcount). Display as "~N transactions" |

**Errors:** 400 for invalid address format.

---

### 7. GET /api/address/{address}/txs

Returns paginated transaction IDs for an address, ordered by chain position (oldest confirmed first, then unconfirmed).

**Query Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `page` | int | 0 | 0 | - | Zero-based page number |
| `page_size` | int | 25 | 1 | 100 | Transactions per page |

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | The queried address |
| `page` | int | Current page (0-based) |
| `page_size` | int | Items per page |
| `total` | int | Total transactions (exact count) |
| `total_pages` | int | `ceil(total / page_size)` |
| `transactions[].txid` | string | Transaction ID |
| `transactions[].height` | int | Block height. Negative or 0 = unconfirmed |
| `transactions[].fee` | int or null | Fee in satoshis. Only for unconfirmed txs |

**Pagination (page-based):**
```
page 1: page=0, page_size=25
page 2: page=1, page_size=25
has_more: page + 1 < total_pages
```

---

### 8. GET /api/address/{address}/utxos

Returns unspent transaction outputs (UTXOs) for an address.

**Query Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `offset` | int | 0 | 0 | - | Skip this many UTXOs |
| `limit` | int | 50 | 1 | 500 | Number of UTXOs to return |

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | The queried address |
| `total` | int | Total UTXOs for this address |
| `offset` | int | The offset used |
| `limit` | int | The limit used |
| `utxos[].txid` | string | Transaction ID that created this UTXO |
| `utxos[].vout` | int | Output index within that transaction |
| `utxos[].value` | int | Value in **satoshis** |
| `utxos[].height` | int | Block height where this UTXO was created |

**Pagination (offset/limit):** Next page: `offset = offset + limit`. Continue until `offset >= total`.

---

### 9. GET /api/search?q={query}

Auto-detects the type of the search query. Use for universal search bar implementation.

**Query Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `q` | string | Yes | Search query (1-200 characters) |

**Detection logic:**

| Input Pattern | Detected As |
|---------------|-------------|
| All digits | Block height |
| 64 hex chars starting with `0000` | Block hash (tried first), then tx hash |
| 64 hex chars (other) | Tx hash (tried first), then block hash |
| Valid base58check address | Address |
| Anything else | Not found |

**Response fields:**

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | `"block"`, `"tx"`, `"address"`, or `"none"` |
| `query` | string | The original search query |
| `hash` | string or null | Block hash (only when type is `"block"`) |
| `height` | int or null | Block height (only when type is `"block"`) |
| `address` | string or null | Address (only when type is `"address"`) |
| `txid` | string or null | Transaction ID (only when type is `"tx"`) |
| `message` | string or null | Message (only when type is `"none"`) |

**Frontend routing:** Based on `type`, navigate to: block detail, tx detail, address detail, or show "not found".

---

## Error Responses

All errors return JSON with a `detail` field: `{"detail": "Error message here"}`

| HTTP Code | Meaning |
|-----------|---------|
| 400 | Bad Request - invalid input format |
| 404 | Not Found - entity doesn't exist |
| 502 | Bad Gateway - backend service error |
| 500 | Internal Error |

---

## Implementation Guidelines

### Value Display

- **Transaction values** (`/api/tx/*`, `/api/block/*/txs`): already in BSV. Display with up to 8 decimal places.
- **Address balances and UTXO values** (`/api/address/*`): in satoshis. Divide by `100000000` for BSV.
- Format: `21.91747703 BSV` or `2,191,747,703 sats`

### Navigation Links

Every response contains identifiers to link between pages:

- Block header: `previousblockhash`/`nextblockhash` for block navigation, `hash`/`height` as path param
- Block tx list: `txid` links to `/api/tx/{txid}`
- Tx inputs: `txid` (previous tx) and `address` link to their detail pages
- Tx outputs: `addresses[]` link to `/api/address/{address}`
- Tx: `blockhash`/`blockheight` link back to block
- Address tx list: `txid` links to `/api/tx/{txid}`
- Address UTXOs: `txid` links to `/api/tx/{txid}`

### Coinbase Transactions

First transaction in every block. Special characteristics:
- `is_coinbase: true`
- Input has `coinbase` hex data instead of `txid`/`vout`
- No input `value` or `address` (newly created coins)
- `fee` and `total_input_value` are `null`

### Unconfirmed Transactions

- `confirmations: 0`, `blockhash: null`, `blockheight: null`, `time: null`
- In address history: `height` of 0 or -1, appear after confirmed transactions
- In address history: include `fee` field (satoshis); confirmed txs have `fee: null`
