# BSV Block Explorer API Reference

Base URL: `http://localhost:8000`

All endpoints return JSON. All responses use `Content-Type: application/json`. The API is read-only (GET requests only). CORS is enabled for all origins.

## Units and Conventions

- **BSV values in transaction endpoints** (`/api/tx/*`, `/api/block/*/txs`) are in **BSV** (decimal, e.g. `50.0` = 50 BSV).
- **BSV values in address endpoints** (`/api/address/*`) are in **satoshis** (integer, e.g. `2191747703` = 21.91747703 BSV). Divide by 100,000,000 to convert to BSV.
- **Block hashes** are 64-character lowercase hex strings, typically starting with leading zeros (e.g. `000000000003ba27...`).
- **Transaction IDs (txid)** are 64-character lowercase hex strings.
- **Addresses** are base58check-encoded strings starting with `1` (P2PKH) or `3` (P2SH), typically 25-34 characters.
- **Timestamps** (`time`, `blocktime`, `mediantime`) are Unix epoch seconds.
- **Height** values of `-1` or `0` in transaction history indicate unconfirmed (mempool) transactions. Positive values are confirmed block heights.

---

## Endpoints

### 1. GET /api/status

Returns current chain state and mempool statistics.

**Parameters:** None

**Response:**

```json
{
    "chain": "main",
    "blocks": 944238,
    "headers": 944238,
    "bestblockhash": "00000000000000001b2ca874381517c49dcf87f4d121603a85aeae9fd86ba2b0",
    "difficulty": 33809847902.85233,
    "mediantime": 1775844593,
    "chainwork": "0000000000000000000000000000000000000000016c2155cfc09f391a9206b6",
    "mempool": {
        "size": 9630,
        "bytes": 5947695,
        "maxmempool": 16384000000,
        "mempoolminfee": 0.0
    }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `chain` | string | Network name. Always `"main"` on mainnet |
| `blocks` | int | Current block height (number of blocks in the chain) |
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

**Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `limit` | int | 10 | 1 | 50 | Number of recent blocks to return |

**Response:** Array of block header objects (same schema as `/api/block/{id}`), ordered newest first.

```json
[
    {
        "hash": "00000000000000001b2ca874381517c49dcf87f4d121603a85aeae9fd86ba2b0",
        "height": 944238,
        "version": 855678976,
        "time": 1775846773,
        "mediantime": 1775844593,
        "nonce": 2985634099,
        "bits": "1820851c",
        "difficulty": 33809847902.85233,
        "size": 721299,
        "num_tx": 1988,
        "previousblockhash": "000000000000000016989c09f9afd9752823f684986b87a3e03a3db61d1ba855",
        "nextblockhash": null,
        "confirmations": 1,
        "merkleroot": "85a141760844465c82f0962ec63a9d7d8a2ebbe4703fd7325889198a01ec9956"
    },
    {
        "hash": "000000000000000016989c09f9afd9752823f684986b87a3e03a3db61d1ba855",
        "height": 944237,
        "version": 939524096,
        "time": 1775846611,
        "mediantime": 1775843946,
        "nonce": 2666510989,
        "bits": "18206142",
        "difficulty": 33956077626.02208,
        "size": 18548448,
        "num_tx": 3694,
        "previousblockhash": "0000000000000000142fb2dada87f028e24abc99ceffd055bb3160cca5add822",
        "nextblockhash": "00000000000000001b2ca874381517c49dcf87f4d121603a85aeae9fd86ba2b0",
        "confirmations": 2,
        "merkleroot": "e66bcc262ca2a551787adad402562cd8167fb4d1b473e17549d9db6d54a6e2c3"
    }
]
```

**Notes:**
- The first element is always the current chain tip.
- `nextblockhash` is `null` for the most recent block.

---

### 3. GET /api/block/{hash_or_height}

Returns a single block header. Does NOT include transactions (use `/api/block/{id}/txs` for that).

**Path Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `hash_or_height` | string | Either a block height as digits (e.g. `"100000"`) or a 64-character hex block hash |

**Response:**

```json
{
    "hash": "000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506",
    "height": 100000,
    "version": 1,
    "time": 1293623863,
    "mediantime": 1293622620,
    "nonce": 274148111,
    "bits": "1b04864c",
    "difficulty": 14484.1623612254,
    "size": 957,
    "num_tx": 4,
    "previousblockhash": "000000000002d01c1fccc21636b607dfd930d31d01c3a62104612a1719011250",
    "nextblockhash": "00000000000080b66c911bd5ba14a74260057311eaeb1982802f7010f1a9f090",
    "confirmations": 844237,
    "merkleroot": "f3e94742aca4b5ef85488dc37c06c3282295ffec960994b2c0d5ac2a25a95766"
}
```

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
| `previousblockhash` | string or null | Hash of the previous block. `null` only for the genesis block (height 0) |
| `nextblockhash` | string or null | Hash of the next block. `null` if this is the chain tip |
| `confirmations` | int | Number of blocks after this one (1 = chain tip) |
| `merkleroot` | string | Merkle root of all transactions in the block |

**Errors:**

| Code | Body | When |
|------|------|------|
| 400 | `{"detail": "Invalid block hash or height"}` | Input is not digits or 64-char hex |
| 404 | `{"detail": "Block not found"}` | No block exists at this height/hash |

---

### 4. GET /api/block/{hash_or_height}/txs

Returns a paginated list of transaction summaries for a block.

**Path Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `hash_or_height` | string | Block height (digits) or 64-char hex block hash |

**Query Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `offset` | int | 0 | 0 | - | Skip this many transactions from the start |
| `limit` | int | 25 | 1 | 50 | Number of transactions to return |

**Response:**

```json
{
    "block_hash": "000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506",
    "block_height": 100000,
    "total_txs": 4,
    "offset": 0,
    "limit": 2,
    "transactions": [
        {
            "txid": "8c14f0db3df150123e6f3dbbf30f8b955a8249b62ac1d1ff16284aefa3d06d87",
            "size": 135,
            "vin_count": 1,
            "vout_count": 1,
            "total_output_value": 50.0,
            "is_coinbase": true
        },
        {
            "txid": "fff2525b8931402dd09222c50775608f75787bd2b87e56995a7bdd30f79702c4",
            "size": 259,
            "vin_count": 1,
            "vout_count": 2,
            "total_output_value": 50.0,
            "is_coinbase": false
        }
    ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `block_hash` | string | The block's hash |
| `block_height` | int | The block's height |
| `total_txs` | int | Total number of transactions in the block. Use for pagination math |
| `offset` | int | The offset used for this request |
| `limit` | int | The limit used for this request |
| `transactions` | array | Array of transaction summaries |
| `transactions[].txid` | string | Transaction ID |
| `transactions[].size` | int | Transaction size in bytes |
| `transactions[].vin_count` | int | Number of inputs |
| `transactions[].vout_count` | int | Number of outputs |
| `transactions[].total_output_value` | float | Sum of all output values in BSV |
| `transactions[].is_coinbase` | bool | `true` for the first transaction in every block (miner reward) |

**Pagination:** Use `offset` and `limit`. To iterate all transactions in a block:
- Start with `offset=0&limit=50`
- Next page: `offset=50&limit=50`
- Continue until `offset >= total_txs`

**Notes:**
- The first transaction (`offset=0`) is always the coinbase transaction.
- BSV blocks can contain thousands of transactions. `total_txs` can be 40,000+.

---

### 5. GET /api/tx/{txid}

Returns a fully decoded transaction with inputs and outputs.

**Path Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `txid` | string | 64-character hex transaction ID |

**Response (normal transaction with enriched inputs):**

```json
{
    "txid": "fff2525b8931402dd09222c50775608f75787bd2b87e56995a7bdd30f79702c4",
    "hash": "fff2525b8931402dd09222c50775608f75787bd2b87e56995a7bdd30f79702c4",
    "version": 1,
    "size": 259,
    "locktime": 0,
    "vin": [
        {
            "txid": "87a157f3fd88ac7907c05fc55e271dc4acdc5605d187d646604ca8c0e9382e03",
            "vout": 0,
            "coinbase": null,
            "sequence": 4294967295,
            "value": 50.0,
            "address": "1BNwxHGaFbeUBitpjy2AsKpJ29Ybxntqvb"
        }
    ],
    "vout": [
        {
            "value": 5.56,
            "n": 0,
            "script_type": "pubkeyhash",
            "addresses": [
                "1JqDybm2nWTENrHvMyafbSXXtTk5Uv5QAn"
            ],
            "script_hex": "76a914c398efa9c392ba6013c5e04ee729755ef7f58b3288ac"
        },
        {
            "value": 44.44,
            "n": 1,
            "script_type": "pubkeyhash",
            "addresses": [
                "1EYTGtG4LnFfiMvjJdsU7GMGCQvsRSjYhx"
            ],
            "script_hex": "76a914948c765a6914d43f2a7ac177da2c2f6b52de3d7c88ac"
        }
    ],
    "blockhash": "000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506",
    "blockheight": 100000,
    "confirmations": 844237,
    "time": 1293623863,
    "blocktime": 1293623863,
    "is_coinbase": false,
    "inputs_enriched": true,
    "total_input_value": 50.0,
    "total_output_value": 50.0,
    "fee": 0.0
}
```

**Response (coinbase transaction):**

```json
{
    "txid": "8c14f0db3df150123e6f3dbbf30f8b955a8249b62ac1d1ff16284aefa3d06d87",
    "hash": "8c14f0db3df150123e6f3dbbf30f8b955a8249b62ac1d1ff16284aefa3d06d87",
    "version": 1,
    "size": 135,
    "locktime": 0,
    "vin": [
        {
            "txid": null,
            "vout": null,
            "coinbase": "044c86041b020602",
            "sequence": 4294967295,
            "value": null,
            "address": null
        }
    ],
    "vout": [
        {
            "value": 50.0,
            "n": 0,
            "script_type": "pubkey",
            "addresses": [
                "1HWqMzw1jfpXb3xyuUZ4uWXY4tqL2cW47J"
            ],
            "script_hex": "41041b0e8c2567c12536aa13357b79a073dc4444acb83c4ec7a0e2f99dd7457516c5817242da796924ca4e99947d087fedf9ce467cb9f7c6287078f801df276fdf84ac"
        }
    ],
    "blockhash": "000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506",
    "blockheight": 100000,
    "confirmations": 844237,
    "time": 1293623863,
    "blocktime": 1293623863,
    "is_coinbase": true,
    "inputs_enriched": false,
    "total_input_value": null,
    "total_output_value": 50.0,
    "fee": null
}
```

**Top-level fields:**

| Field | Type | Description |
|-------|------|-------------|
| `txid` | string | Transaction ID |
| `hash` | string | Transaction hash (same as txid for non-segwit) |
| `version` | int | Transaction version |
| `size` | int | Transaction size in bytes |
| `locktime` | int | Lock time (block height or Unix timestamp threshold) |
| `vin` | array | Inputs (see below) |
| `vout` | array | Outputs (see below) |
| `blockhash` | string or null | Block containing this tx. `null` if unconfirmed |
| `blockheight` | int or null | Block height. `null` if unconfirmed |
| `confirmations` | int | Number of confirmations. `0` if unconfirmed |
| `time` | int or null | Block timestamp. `null` if unconfirmed |
| `blocktime` | int or null | Same as `time` |
| `is_coinbase` | bool | `true` if this is a coinbase (miner reward) transaction |
| `inputs_enriched` | bool | `true` if input `value` and `address` fields are populated. See note below |
| `total_input_value` | float or null | Sum of all input values in BSV. `null` if coinbase or not enriched |
| `total_output_value` | float | Sum of all output values in BSV |
| `fee` | float or null | Transaction fee in BSV (`total_input - total_output`). `null` if coinbase or not enriched |

**Input fields (`vin[]`):**

| Field | Type | Description |
|-------|------|-------------|
| `txid` | string or null | The txid of the output being spent. `null` for coinbase inputs |
| `vout` | int or null | The output index being spent. `null` for coinbase inputs |
| `coinbase` | string or null | Coinbase data (hex). Only present for coinbase transactions, otherwise `null` |
| `sequence` | int | Sequence number |
| `value` | float or null | BSV value of the input (from the previous output). `null` if coinbase or not enriched |
| `address` | string or null | Address of the input (from the previous output). `null` if coinbase or not enriched |

**Output fields (`vout[]`):**

| Field | Type | Description |
|-------|------|-------------|
| `value` | float | Output value in BSV |
| `n` | int | Output index (0-based) |
| `script_type` | string or null | Script type: `"pubkeyhash"`, `"scripthash"`, `"pubkey"`, `"multisig"`, `"nulldata"` (OP_RETURN), or `"nonstandard"` |
| `addresses` | array of string | Addresses associated with this output. Usually 1 element. Can be empty for `nulldata`/`nonstandard` |
| `script_hex` | string | Raw output script in hex |

**Input enrichment:**

The API looks up each input's previous transaction to populate `value` and `address`. This is done for transactions with **20 or fewer inputs**. For transactions with more than 20 inputs, `inputs_enriched` will be `false`, and all `value`/`address` fields in `vin` will be `null`. Coinbase transactions always have `inputs_enriched: false` since coinbase inputs have no previous transaction.

When `inputs_enriched` is `false`, `total_input_value` and `fee` will also be `null`.

**Errors:**

| Code | Body | When |
|------|------|------|
| 400 | `{"detail": "Invalid transaction ID"}` | txid is not 64-char hex |
| 404 | `{"detail": "Transaction not found"}` | No tx with this ID exists |

---

### 6. GET /api/address/{address}

Returns an address summary: balance and transaction count.

**Path Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `address` | string | Bitcoin address starting with `1` (P2PKH) or `3` (P2SH) |

**Response:**

```json
{
    "address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
    "balance_confirmed": 2191747703,
    "balance_unconfirmed": 0,
    "balance_total": 2191747703,
    "tx_count": 20947,
    "tx_count_exact": false
}
```

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | The queried address |
| `balance_confirmed` | int | Confirmed balance in **satoshis**. Divide by 100,000,000 for BSV |
| `balance_unconfirmed` | int | Unconfirmed (mempool) balance in **satoshis**. Can be negative (pending spends) |
| `balance_total` | int | `balance_confirmed + balance_unconfirmed` in **satoshis** |
| `tx_count` | int | Total number of transactions involving this address |
| `tx_count_exact` | bool | `false` = fast approximate count (may overcount slightly). `true` = exact count |

**Notes:**
- `tx_count` with `tx_count_exact: false` is a fast upper-bound estimate. It may be a few percent higher than the actual count. Suitable for display as "~20,947 transactions".
- Some addresses on BSV have millions of transactions.

**Errors:**

| Code | Body | When |
|------|------|------|
| 400 | `{"detail": "Invalid Bitcoin address"}` | Not a valid base58check address |

---

### 7. GET /api/address/{address}/txs

Returns a paginated list of transaction IDs for an address, ordered by chain position (oldest confirmed first, then unconfirmed).

**Path Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `address` | string | Bitcoin address |

**Query Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `page` | int | 0 | 0 | - | Zero-based page number |
| `page_size` | int | 25 | 1 | 100 | Number of transactions per page |

**Response:**

```json
{
    "address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
    "page": 0,
    "page_size": 3,
    "total": 20610,
    "total_pages": 6870,
    "transactions": [
        {
            "txid": "3387418aaddb4927209c5032f515aa442a6587d6e54677f08a03b8fa7789e688",
            "height": 123723,
            "fee": null
        },
        {
            "txid": "4574958d135e66a53abf9c61950aba340e9e140be50efeea9456aa9f92bf40b5",
            "height": 127280,
            "fee": null
        },
        {
            "txid": "8b960c87f9f1a6e6910e214fcf5f9c69b60319ba58a39c61f299548412f5a1c6",
            "height": 127909,
            "fee": null
        }
    ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | The queried address |
| `page` | int | Current page number (0-based) |
| `page_size` | int | Items per page |
| `total` | int | Total number of transactions (exact count) |
| `total_pages` | int | `ceil(total / page_size)`. 0 if no transactions |
| `transactions` | array | Array of transaction references |
| `transactions[].txid` | string | Transaction ID. Use `/api/tx/{txid}` to get full details |
| `transactions[].height` | int | Block height where this transaction was confirmed. Negative = unconfirmed (0 = unconfirmed, -1 = unconfirmed with unconfirmed parent) |
| `transactions[].fee` | int or null | Fee in satoshis. Only present for unconfirmed (mempool) transactions, `null` for confirmed |

**Pagination:** Use `page` and `page_size`. To get the next page, increment `page` by 1. Requesting a page beyond `total_pages` returns an empty `transactions` array.

**Notes:**
- Transactions are ordered by chain position: confirmed transactions first (ascending block height), then unconfirmed.
- `total` here may differ slightly from `tx_count` in `/api/address/{address}` because that endpoint uses a fast approximate count, while this endpoint returns an exact count.
- To get full transaction details, call `/api/tx/{txid}` for each transaction.

---

### 8. GET /api/address/{address}/utxos

Returns the unspent transaction outputs (UTXOs) for an address.

**Path Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `address` | string | Bitcoin address |

**Query Parameters:**

| Param | Type | Default | Min | Max | Description |
|-------|------|---------|-----|-----|-------------|
| `offset` | int | 0 | 0 | - | Skip this many UTXOs |
| `limit` | int | 50 | 1 | 500 | Number of UTXOs to return |

**Response:**

```json
{
    "address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
    "total": 20947,
    "offset": 0,
    "limit": 3,
    "utxos": [
        {
            "txid": "827b79bd5f27013ef39b341e97652e3cdc4cfe33d830fbe876df5921522dc9de",
            "vout": 0,
            "value": 1,
            "height": 782569
        },
        {
            "txid": "f88336597587d15e0fb7e03b811aa5bd70e900ca5f020351375fe4f7da01ce86",
            "vout": 0,
            "value": 1,
            "height": 770732
        },
        {
            "txid": "98d8544ee3b449dd6c56e49da9edf7e53d6eee8aba875c54182160208bcb71c9",
            "vout": 0,
            "value": 1,
            "height": 772638
        }
    ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `address` | string | The queried address |
| `total` | int | Total number of UTXOs for this address |
| `offset` | int | The offset used |
| `limit` | int | The limit used |
| `utxos` | array | Array of UTXOs |
| `utxos[].txid` | string | Transaction ID that created this UTXO |
| `utxos[].vout` | int | Output index within that transaction |
| `utxos[].value` | int | Value in **satoshis** |
| `utxos[].height` | int | Block height where this UTXO was created |

**Pagination:** Use `offset` and `limit`. Next page: `offset = offset + limit`. Continue until `offset >= total`.

---

### 9. GET /api/search?q={query}

Auto-detects the type of the search query and returns a typed result. Use this to implement a universal search bar.

**Query Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `q` | string | Yes | Search query (1-200 characters) |

**Detection logic:**

| Input Pattern | Detected As | Example |
|---------------|-------------|---------|
| All digits | Block height | `100000` |
| 64 hex chars starting with `0000` | Block hash (tried first), then tx hash | `000000000003ba27...` |
| 64 hex chars (other) | Tx hash (tried first), then block hash | `fff2525b893140...` |
| Valid base58check address | Address | `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa` |
| Anything else | Not found | `hello` |

**Response (block found by height):**

```json
{
    "type": "block",
    "query": "100000",
    "hash": "000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506",
    "height": 100000,
    "address": null,
    "txid": null,
    "message": null
}
```

**Response (block found by hash):**

```json
{
    "type": "block",
    "query": "000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506",
    "hash": "000000000003ba27aa200b1cecaad478d2b00432346c3f1f3986da1afd33e506",
    "height": 100000,
    "address": null,
    "txid": null,
    "message": null
}
```

**Response (transaction found):**

```json
{
    "type": "tx",
    "query": "fff2525b8931402dd09222c50775608f75787bd2b87e56995a7bdd30f79702c4",
    "hash": null,
    "height": null,
    "address": null,
    "txid": "fff2525b8931402dd09222c50775608f75787bd2b87e56995a7bdd30f79702c4",
    "message": null
}
```

**Response (address found):**

```json
{
    "type": "address",
    "query": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
    "hash": null,
    "height": null,
    "address": "1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa",
    "txid": null,
    "message": null
}
```

**Response (not found):**

```json
{
    "type": "none",
    "query": "asdfghjkl",
    "hash": null,
    "height": null,
    "address": null,
    "txid": null,
    "message": "Unrecognized query format"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | One of: `"block"`, `"tx"`, `"address"`, `"none"` |
| `query` | string | The original search query |
| `hash` | string or null | Block hash (only when `type` is `"block"`) |
| `height` | int or null | Block height (only when `type` is `"block"`) |
| `address` | string or null | Address (only when `type` is `"address"`) |
| `txid` | string or null | Transaction ID (only when `type` is `"tx"`) |
| `message` | string or null | Human-readable message (only when `type` is `"none"`) |

**How to use in a frontend:** Call this endpoint when the user submits a search. Based on `type`, navigate to the appropriate page:
- `"block"` -> block detail page using `hash` or `height`
- `"tx"` -> transaction detail page using `txid`
- `"address"` -> address detail page using `address`
- `"none"` -> show "not found" message using `message`

---

## Error Responses

All errors return JSON with a `detail` field:

```json
{"detail": "Error message here"}
```

| HTTP Code | Meaning | When |
|-----------|---------|------|
| 400 | Bad Request | Invalid input format (bad hash, bad address, etc.) |
| 404 | Not Found | Block, transaction, or address not found |
| 502 | Bad Gateway | Backend service (Bitcoin node or ElectrumR) returned an error |
| 500 | Internal Error | Unexpected server error. Body: `{"error": "Internal server error"}` |

---

## Practical Notes for Building a Frontend

### Value Display

- Transaction values (`/api/tx/*`, `/api/block/*/txs`) are already in BSV. Display directly with up to 8 decimal places.
- Address balances and UTXO values (`/api/address/*`) are in satoshis. Divide by `100000000` for BSV display.
- Format suggestion: `21.91747703 BSV` or `2,191,747,703 sats`

### Navigation Links

Every response contains the identifiers needed to link between pages:

- Block header has `previousblockhash` and `nextblockhash` for block-to-block navigation.
- Block header has `hash` and `height` (either works as the path parameter).
- Block transaction list has `txid` for each tx -> links to `/api/tx/{txid}`.
- Transaction inputs have `txid` (the previous tx) -> links to `/api/tx/{txid}`.
- Transaction inputs have `address` -> links to `/api/address/{address}`.
- Transaction outputs have `addresses[]` -> links to `/api/address/{address}`.
- Transaction has `blockhash` and `blockheight` -> links back to the block.
- Address transaction list has `txid` -> links to `/api/tx/{txid}`.
- Address UTXO list has `txid` -> links to `/api/tx/{txid}`.

### Pagination Patterns

The API uses two pagination styles:

**Offset/limit** (block txs, address UTXOs):
```
page 1: offset=0, limit=25
page 2: offset=25, limit=25
page N: offset=(N-1)*25, limit=25
has_more: offset + limit < total
```

**Page-based** (address txs):
```
page 1: page=0, page_size=25
page 2: page=1, page_size=25
page N: page=N-1, page_size=25
has_more: page + 1 < total_pages
```

### Large Data Handling

- Some blocks have 40,000+ transactions. Always paginate block transactions.
- Some addresses have 20,000+ UTXOs and millions of transactions. Always paginate.
- The `num_tx` field on block headers and `total` fields on paginated responses tell you the full count before fetching everything.

### Coinbase Transactions

The first transaction in every block is a coinbase transaction (miner reward). These have special characteristics:
- `is_coinbase: true`
- Input has `coinbase` hex data instead of `txid`/`vout`
- No input `value` or `address` (these coins are newly created, not spent from a previous output)
- `fee` is `null`
- `total_input_value` is `null`

### Unconfirmed Transactions

- Unconfirmed txs have `confirmations: 0`, `blockhash: null`, `blockheight: null`, `time: null`.
- In address history, unconfirmed txs have `height` of 0 or -1 and appear after all confirmed transactions.
- In address history, unconfirmed txs include a `fee` field (in satoshis); confirmed txs have `fee: null`.
