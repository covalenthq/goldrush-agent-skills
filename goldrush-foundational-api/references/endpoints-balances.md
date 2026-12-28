---
title: "Balance Endpoints (goldrush-foundational-api skill reference)"
description: "Balance Endpoints: a reference file of the goldrush-foundational-api Agent Skill, generated from the GoldRush docs for AI agents."
---

## Bitcoin Balance API

**Operation Identity:**
- Operation ID: `getBitcoinBalanceForWalletAddress`
- `GET /v1/btc-mainnet/address/{walletAddress}/balances_v2/`
- SDK: `BitcoinService.getBitcoinNonHdWalletBalances()`

**Role:** specialized | **Credit Cost:** 1 per call | **API Type:** REST

**Chains:** btc-mainnet

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `walletAddress` | string | Yes | The requested bitcoin non-HD address. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, and `GBP`. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `contract_display_name` | `string` | A display-friendly name for the contract. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `logo_urls` | `object` | The contract logo URLs. |
| `last_transferred_at` | `string` | The timestamp when the token was transferred. |
| `block_height` | `integer` | The height of the block. |
| `is_native_token` | `boolean` | Indicates if a token is the chain's native gas token, eg: ETH on Ethereum. |
| `type` | `string` | One of `cryptocurrency`, `stablecoin`, `nft` or `dust`. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `balance_24h` | `string` | b;The 24h asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `quote_rate` | `number` | The exchange rate for the requested quote currency. |
| `quote_rate_24h` | `number` | The 24h exchange rate for the requested quote currency. |
| `quote` | `number` | The current balance converted to fiat in `quote-currency`. |
| `quote_24h` | `number` | The 24h balance converted to fiat in `quote-currency`. |
| `pretty_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `pretty_quote_24h` | `string` | A prettier version of the 24h quote for rendering purposes. |


**Credit Cost:** 1 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

**Related Bitcoin endpoints:** **Bitcoin HD Wallet Balance API** · **Historical Bitcoin Balance API** · **Bitcoin Transaction History API** · **Bitcoin chain overview**

#### Related guides

- [Bitcoin wallet address lookup and transaction tracking: a developer's guide](https://goldrush.dev/guides/comprehensive-guide-to-bitcoin-wallet-lookup-and-transaction-tracking/)

---

## Bitcoin HD Wallet Balance API

**Operation Identity:**
- Operation ID: `getBitcoinHdWalletBalances`
- `GET /v1/btc-mainnet/address/{walletAddress}/hd_wallets/`
- SDK: `BitcoinService.getBitcoinHdWalletBalances()`

**Role:** specialized | **Credit Cost:** 0.1 per item | **API Type:** REST

**Use Cases:** wallets, accounting-tax-reporting, portfolio-tracking

**Chains:** btc-mainnet

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `walletAddress` | string | Yes | The extended public key (xPub/yPub/zPub) of the HD wallet. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert the balance to. Supports `USD`, `CAD`, `EUR`, etc. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The extended public key (xPub/yPub/zPub) or HD wallet address. |
| `chain_id` | `integer` | The requested chain ID eg: `20090103`. |
| `chain_name` | `string` | The requested chain name eg: `btc-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `items` | `array` | List of HD wallet balance items, each containing derived addresses and balances. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `child_address` | `string` | The specific Bitcoin address derived from the HD wallet. |
| `address_path` | `string` | Derivation path used to derive the specific Bitcoin address, e.g., `M/0H/0/0`. |
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The name of the token, e.g., `Bitcoin`. |
| `contract_ticker_symbol` | `string` | The ticker symbol for the token, e.g., `BTC`. |
| `contract_address` | `string` | Address placeholder for native tokens like BTC. |
| `contract_display_name` | `string` | A display-friendly name for the token, e.g., `Bitcoin`. |
| `supports_erc` | `array<string>` | Typically null for Bitcoin, but left for compatibility. |
| `logo_urls` | `object` | The contract logo URLs. |
| `last_transferred_at` | `string` | The timestamp when the token was last transferred. |
| `is_native_token` | `boolean` | Indicates if a token is the chain's native gas token, eg: BTC on Bitcoin. |
| `type` | `string` | One of `cryptocurrency`, `stablecoin`, `nft` or `dust`. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `balance_24h` | `string` | b;The 24h asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `quote_rate` | `number` | The exchange rate for the requested quote currency. |
| `quote_rate_24h` | `number` | The 24h exchange rate for the requested quote currency. |
| `quote` | `number` | The current balance converted to fiat in `quote-currency`. |
| `quote_24h` | `number` | The 24h balance converted to fiat in `quote-currency`. |
| `pretty_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `pretty_quote_24h` | `string` | A prettier version of the 24h quote for rendering purposes. |


**Credit Cost:** 0.1 per item

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** Requests that return status 200 and no data cost 0.1 credits.

**Related Bitcoin endpoints:** **Bitcoin Balance API** · **Historical Bitcoin Balance API** · **Bitcoin Transaction History API** · **Bitcoin chain overview**

#### Related guides

- [Bitcoin wallet address lookup and transaction tracking: a developer's guide](https://goldrush.dev/guides/comprehensive-guide-to-bitcoin-wallet-lookup-and-transaction-tracking/)

- [What is a deterministic (HD) wallet and how does it work?](https://goldrush.dev/guides/what-are-deterministic-wallets-and-how-they-work/)

---

## ERC-20 Token Transfers API

**Operation Identity:**
- Operation ID: `getErc20TransfersForWalletAddress`
- `GET /v1/{chainName}/address/{walletAddress}/transfers_v2/`
- SDK: `BalanceService.getErc20TransfersForWalletAddress()`

**Role:** primary | **Credit Cost:** 0.05 per item | **API Type:** REST

**Chains:** All supported chains

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, and `GBP`. |
| `contract-address` | string | Yes | - | The requested contract address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |
| `starting-block` | integer | No | 0 | The block height to start from, defaults to `0`. |
| `ending-block` | integer | No | current | The block height to end at, defaults to current block height. |
| `page-size` | integer | No | 100 | Number of items per page. Omitting this parameter defaults to 100. |
| `page-number` | integer | No | - | 0-indexed page number to begin pagination. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `items` | `array` | List of response items. |
| `pagination` | `object` | Pagination metadata. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `block_signed_at` | `string` | The block signed timestamp in UTC. |
| `block_height` | `integer` | The height of the block. |
| `block_hash` | `string` | The hash of the block. Use it to remove transactions from re-org-ed blocks. |
| `tx_hash` | `string` | The requested transaction hash. |
| `tx_offset` | `integer` | The offset is the position of the tx in the block. |
| `successful` | `boolean` | Whether or not transaction is successful. |
| `miner_address` | `string` | The address of the miner. |
| `from_address` | `string` | The sender's wallet address. |
| `to_address` | `string` | The receiver's wallet address. |
| `value` | `string` | b;The value attached to this tx. |
| `value_quote` | `number` | The value attached in `quote-currency` to this tx. |
| `pretty_value_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `gas_metadata` | `object` | The requested chain native gas token metadata. |
| `gas_offered` | `integer` |  |
| `gas_spent` | `integer` | The gas spent for this tx. |
| `gas_price` | `integer` | The gas price at the time of this tx. |
| `fees_paid` | `string` | b;The transaction's gas_price * gas_spent, denoted in wei. |
| `gas_quote` | `number` | The gas spent in `quote-currency` denomination. |
| `pretty_gas_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `gas_quote_rate` | `number` | The native gas exchange rate for the requested `quote-currency`. |
| `transfers` | `array<object>` |  |

### Pagination Fields

| Field | Type | Description |
|-------|------|-------------|
| `has_more` | `boolean` | True if there is another page. |
| `page_number` | `integer` | The requested page number. |
| `page_size` | `integer` | The requested number of items on the current page. |
| `total_count` | `integer` | The total number of items across all pages for this request. |


**Credit Cost:** 0.05 per item

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

#### Related guides

- [How to calculate crypto cost basis and capital gains](https://goldrush.dev/guides/calculate-crypto-cost-basis-and-capital-gains-with-covalent/)

- [Build your own crypto tax calculator with Google Sheets](https://goldrush.dev/guides/diy-build-your-own-crypto-tax-calculator-with-google-sheets/)

---

## Historical Bitcoin Balance API

**Operation Identity:**
- Operation ID: `getHistoricalBitcoinBalanceForWalletAddress`
- `GET /v1/btc-mainnet/address/{walletAddress}/historical_balances/`
- SDK: `BitcoinService.getBitcoinNonHdWalletBalances()`

**Role:** specialized | **Credit Cost:** 1 per call | **API Type:** REST

**Use Cases:** accounting-tax-reporting, audit-compliance-forensics, portfolio-tracking

**Chains:** btc-mainnet

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `walletAddress` | string | Yes | Only Bitcoin non-HD addresses are supported. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, and `GBP`. |
| `block-height` | integer | No | the | Ending block to define a block range. Omitting this parameter defaults to the latest block height. |
| `date` | string | No | the | Ending date to define a block range (YYYY-MM-DD). Omitting this parameter defaults to the current date. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `logo_url` | `string` | The contract logo URL. |
| `block_height` | `integer` | The height of the block. |
| `last_transferred_block_height` | `integer` | The block height when the token was last transferred. |
| `contract_display_name` | `string` |  |
| `last_transferred_at` | `string` | The timestamp when the token was transferred. |
| `is_native_token` | `boolean` | Indicates if a token is the chain's native gas token, eg: ETH on Ethereum. |
| `type` | `string` | One of `cryptocurrency`, `stablecoin`, `nft` or `dust`. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `quote_rate` | `number` | The exchange rate for the requested quote currency. |
| `quote` | `number` | The current balance converted to fiat in `quote-currency`. |
| `pretty_quote` | `string` | A prettier version of the quote for rendering purposes. |


**Credit Cost:** 1 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** For an address's current balance, use the [Bitcoin Balance API](https://goldrush.dev/docs/api-reference/foundational-api/balances/get-bitcoin-balance-for-address/).

**Related Bitcoin endpoints:** **Bitcoin HD Wallet Balance API** · **Bitcoin Balance API** · **Bitcoin Transaction History API** · **Bitcoin chain overview**

---

## Historical Portfolio Value API

**Operation Identity:**
- Operation ID: `getHistoricalPortfolioForWalletAddress`
- `GET /v1/{chainName}/address/{walletAddress}/portfolio_v2/`
- SDK: `BalanceService.getHistoricalPortfolioForWalletAddress()`

**Role:** primary | **Credit Cost:** 2 per 30 days | **API Type:** REST

**Use Cases:** portfolio-tracking, accounting-tax-reporting

**Chains:** All supported chains

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, and `GBP`. |
| `days` | integer | No | 30 | The number of days to return data for. Defaults to 30 days. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `logo_url` | `string` | The contract logo URL. |
| `holdings` | `array<object>` |  |


**Credit Cost:** 2 per 30 days

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** Rebasing tokens (e.g. stETH, aTokens, cTokens) are supported on [Foundational Chains](https://goldrush.dev/docs/chains/overview/#foundational-chains).

---

## Historical Token Balance API

**Operation Identity:**
- Operation ID: `getHistoricalTokenBalancesForWalletAddress`
- `GET /v1/{chainName}/address/{walletAddress}/historical_balances/`
- SDK: `BalanceService.getHistoricalTokenBalancesForWalletAddress()`

**Role:** specialized | **Credit Cost:** 1 per call | **API Type:** REST

**Chains:** eth-mainnet, matic-mainnet, bsc-mainnet, base-mainnet, optimism-mainnet, gnosis-mainnet

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, and `GBP`. |
| `no-spam` | boolean | No | - | If `true`, the suspected spam tokens are removed. Supported on all Foundational Chains. |
| `block-height` | integer | No | the | Ending block to define a block range. Omitting this parameter defaults to the latest block height. |
| `date` | string | No | the | Ending date to define a block range (YYYY-MM-DD). Omitting this parameter defaults to the current date. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `logo_url` | `string` | The contract logo URL. |
| `block_height` | `integer` | The height of the block. |
| `last_transferred_block_height` | `integer` | The block height when the token was last transferred. |
| `contract_display_name` | `string` |  |
| `last_transferred_at` | `string` | The timestamp when the token was transferred. |
| `is_native_token` | `boolean` | Indicates if a token is the chain's native gas token, eg: ETH on Ethereum. |
| `type` | `string` | One of `cryptocurrency`, `stablecoin`, `nft` or `dust`. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `quote_rate` | `number` | The exchange rate for the requested quote currency. |
| `quote` | `number` | The current balance converted to fiat in `quote-currency`. |
| `pretty_quote` | `string` | A prettier version of the quote for rendering purposes. |


**Credit Cost:** 1 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** For the tokens an address holds now, use the [Token Balance API](https://goldrush.dev/docs/api-reference/foundational-api/balances/get-token-balances-for-address/).

Endpoint only supported on all [Foundational Chains](https://goldrush.dev/chains/).

Rebasing tokens (e.g. stETH, aTokens, cTokens) also supported on [Foundational Chains](https://goldrush.dev/docs/chains/overview/#foundational-chains).

---

## Native Token Balance API

**Operation Identity:**
- Operation ID: `getNativeTokenBalance`
- `GET /v1/{chainName}/address/{walletAddress}/balances_native/`
- SDK: `BalanceService.getNativeTokenBalance()`

**Role:** primary | **Credit Cost:** 0.5 per call | **API Type:** REST

**Use Cases:** wallets, accounting-tax-reporting, portfolio-tracking

**Chains:** All supported chains

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, and `GBP`. |
| `block-height` | integer | No | the | Ending block to define a block range. Omitting this parameter defaults to the latest block height. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `logo_url` | `string` | The contract logo URL. |
| `block_height` | `integer` | The height of the block. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `quote_rate` | `number` | The exchange rate for the requested quote currency. |
| `quote` | `number` | The current balance converted to fiat in `quote-currency`. |
| `pretty_quote` | `string` | A prettier version of the quote for rendering purposes. |


**Credit Cost:** 0.5 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** Not supported on non-EVM chains such as Bitcoin and Solana.

---

## ERC-20 Token Balance API

**Operation Identity:**
- Operation ID: `getTokenBalancesForWalletAddress`
- `GET /v1/{chainName}/address/{walletAddress}/balances_v2/`
- SDK: `BalanceService.getTokenBalancesForWalletAddress()`

**Role:** primary | **Credit Cost:** 1 per call | **API Type:** REST

**Use Cases:** wallets, portfolio-tracking, accounting-tax-reporting

**Chains:** All supported chains

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, and `GBP`. |
| `no-spam` | boolean | No | - | If `true`, the suspected spam tokens are removed. Supported on all Foundational Chains. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `contract_display_name` | `string` | A display-friendly name for the contract. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `logo_urls` | `object` | The contract logo URLs. |
| `last_transferred_at` | `string` | The timestamp when the token was transferred. |
| `block_height` | `integer` | The height of the block. |
| `is_native_token` | `boolean` | Indicates if a token is the chain's native gas token, eg: ETH on Ethereum. |
| `type` | `string` | One of `cryptocurrency`, `stablecoin`, `nft` or `dust`. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `balance_24h` | `string` | b;The 24h asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `quote_rate` | `number` | The exchange rate for the requested quote currency. |
| `quote_rate_24h` | `number` | The 24h exchange rate for the requested quote currency. |
| `quote` | `number` | The current balance converted to fiat in `quote-currency`. |
| `quote_24h` | `number` | The 24h balance converted to fiat in `quote-currency`. |
| `pretty_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `pretty_quote_24h` | `string` | A prettier version of the 24h quote for rendering purposes. |


**Credit Cost:** 1 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** Rebasing tokens (e.g. stETH, aTokens, cTokens) are supported on [Foundational Chains](https://goldrush.dev/docs/chains/overview/#foundational-chains).

#### Related guides

- [How to get all token balances for a wallet: token balances API vs RPC](https://goldrush.dev/guides/comparing-covalent-token-balances-to-rpc/)

- [How to build a multi-chain crypto portfolio tracker with the GoldRush API](https://goldrush.dev/guides/building-a-web3-portfolio-tracker-with-the-covalent-api/)

---

## Token Holders API

**Operation Identity:**
- Operation ID: `getTokenHoldersV2ForTokenAddress`
- `GET /v1/{chainName}/tokens/{tokenAddress}/token_holders_v2/`
- SDK: `BalanceService.getTokenHoldersV2ForTokenAddress()`

**Role:** specialized | **Credit Cost:** 0.02 per item | **API Type:** REST

**Chains:** eth-mainnet, matic-mainnet, bsc-mainnet, base-mainnet, optimism-mainnet, gnosis-mainnet, arbitrum-mainnet, linea-mainnet, mantle-mainnet, plasma-mainnet (+6 more)

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `tokenAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `no-snapshot` | boolean | No | false | Defaults to `false`. Set to `true` to bypass last snapshot and get the latest token holders list. |
| `block-height` | integer | No | the | Ending block to define a block range. Omitting this parameter defaults to the latest block height. |
| `date` | string | No | the | Ending date to define a block range (YYYY-MM-DD). Omitting this parameter defaults to the current date. |
| `page-size` | integer | No | 100 | Number of items per page. Note: Currently, only values of `100` and `1000` are supported. Omitting this parameter defaults to 100. |
| `page-number` | integer | No | - | 0-indexed page number to begin pagination. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `items` | `array` | List of response items. |
| `pagination` | `object` | Pagination metadata. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `logo_url` | `string` | The contract logo URL. |
| `address` | `string` | The requested address. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `total_supply` | `string` | b;Total supply of this token. |
| `block_height` | `integer` | The height of the block. |

### Pagination Fields

| Field | Type | Description |
|-------|------|-------------|
| `has_more` | `boolean` | True if there is another page. |
| `page_number` | `integer` | The requested page number. |
| `page_size` | `integer` | The requested number of items on the current page. |
| `total_count` | `integer` | The total number of items across all pages for this request. |


**Credit Cost:** 0.02 per item

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** The endpoint returns the latest token holders snapshot for: Ethereum, Polygon, BSC, Optimism, Base, Gnosis, ApeChain, Arbitrum, Avalanche, Berachain, Linea, Mantle, Plasma, Taiko, Unichain, and World Chain.

Querying historical snapshots via `block-height` or `date` is supported only on the [Foundational Chains](https://goldrush.dev/chains/). On other chains, supplying these parameters returns a `400` error.

Page size is either `100` (default) or `1000`.

### What the Token Holders API returns

The Token Holders API returns every address that holds an ERC-20 or ERC-721 token, with its balance, the token's total supply and decimals, and the block the list is from. One endpoint covers the latest holders and holders at any past block or date, on Ethereum, Base, Arbitrum, Polygon, BNB Smart Chain, Optimism and 10 more chains. It is available on every GoldRush plan, including the free trial, at `0.02` credits per holder returned.

Use it for airdrop and reward snapshots, holder concentration and whale tracking, governance voting power at a snapshot block, token and NFT dashboards, and token gating.

### Supported chains

All 16 chains return the latest holders. The Foundational chains (Ethereum, Base, BNB Smart Chain, Polygon, Optimism and Gnosis) also return holders at a past block or date; on the others, `block-height` and `date` return a `400`. **Token Holders chain support** lists every chain with its `chainName` and chain ID.

### Get every holder of a token

Request 1,000 holders per page with `page-size=1000` and step `page-number` from `0` until `pagination.has_more` is `false`:

```bash cURL
curl -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/eth-mainnet/tokens/0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984/token_holders_v2/?page-size=1000&page-number=0"
```

```python Python
import os
import requests

url = "https://api.covalenthq.com/v1/eth-mainnet/tokens/0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984/token_holders_v2/"
headers = {"Authorization": f"Bearer {os.environ['GOLDRUSH_API_KEY']}"}

holders, page = [], 0
while True:
    resp = requests.get(url, headers=headers, params={"page-size": 1000, "page-number": page})
    resp.raise_for_status()
    data = resp.json()["data"]
    holders += data["items"]
    if not data["pagination"]["has_more"]:
        break
    page += 1

print(f"{len(holders)} holders")
```

```javascript JavaScript
const url =
  "https://api.covalenthq.com/v1/eth-mainnet/tokens/0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984/token_holders_v2/";
const headers = { Authorization: `Bearer ${process.env.GOLDRUSH_API_KEY}` };

const holders = [];
for (let page = 0; ; page++) {
  const res = await fetch(`${url}?page-size=1000&page-number=${page}`, { headers });
  if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
  const { data } = await res.json();
  holders.push(...data.items);
  if (!data.pagination.has_more) break;
}
console.log(`${holders.length} holders`);
```

```typescript TypeScript SDK
import { GoldRushClient } from "@covalenthq/client-sdk";

const client = new GoldRushClient(process.env.GOLDRUSH_API_KEY!);

// The SDK pages through the whole list for you.
const holders = [];
for await (const page of client.BalanceService.getTokenHoldersV2ForTokenAddress(
    "eth-mainnet",
    "0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984",
    { pageSize: 1000 },
)) {
    if (page.error) throw new Error(page.error_message ?? "request failed");
    holders.push(...(page.data?.items ?? []));
}
console.log(`${holders.length} holders`);
```

### Count a token's holders

`pagination.total_count` on any page is the number of holders, so one request with the default `page-size=100` answers "how many holders does this token have?" for at most `2` credits:

```bash
curl -s -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/base-mainnet/tokens/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913/token_holders_v2/" \
  | jq '.data.pagination.total_count'
```

### Get token holders at a past date or block

Pass `date` (`YYYY-MM-DD`) or `block-height` to get every holder as of one block, a snapshot for an airdrop or a governance vote. Each item carries the `block_height` it is from, and the same request always returns the same holders.

```bash
curl -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/eth-mainnet/tokens/0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984/token_holders_v2/?date=2025-12-31&page-size=1000"
```

Past snapshots are served on the Foundational chains only. Elsewhere, call without `date` or `block-height` for the latest holders.

### Track holder count over time

Read `total_count` at a series of dates to chart holder growth. Each point is one request at the default `page-size=100`, so at most `2` credits per date:

```python
import os
import requests

url = "https://api.covalenthq.com/v1/eth-mainnet/tokens/0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984/token_holders_v2/"
headers = {"Authorization": f"Bearer {os.environ['GOLDRUSH_API_KEY']}"}

for date in ["2025-03-31", "2025-06-30", "2025-09-30", "2025-12-31"]:
    resp = requests.get(url, headers=headers, params={"date": date})
    resp.raise_for_status()
    print(date, resp.json()["data"]["pagination"]["total_count"])
```

### Find the top holders and whales

With the full list in hand (see [Get every holder of a token](#get-every-holder-of-a-token)), sort by balance for the top holders, or filter by a balance threshold for whales. Balances are raw integers at the token's decimals, so compare them as `BigInt`s:

```javascript
// holders: every item from the paging loop above
const decimals = holders[0].contract_decimals;
const supply = BigInt(holders[0].total_supply);
const BURN = "0x000000000000000000000000000000000000dead";

const ranked = holders
  .filter((h) => h.address !== BURN)
  .map((h) => ({ address: h.address, balance: BigInt(h.balance) }))
  .sort((a, b) => (b.balance > a.balance) - (b.balance  s + h.balance, 0n) * 10_000n) / supply;

// Whales: every holder with at least 1,000,000 tokens
const threshold = 1_000_000n * 10n ** BigInt(decimals);
const whales = ranked.filter((h) => h.balance >= threshold);
```

Take out addresses that can't move tokens, such as the `0x…dead` burn address, before measuring concentration. For Gini and HHI, see **Measuring token holder concentration**.

### Example response

Abridged to one item and the fields that matter here, from UNI holders on Ethereum on 31 December 2025 (balance rounded):

```json
{
  "data": {
    "chain_id": 1,
    "chain_name": "eth-mainnet",
    "items": [
      {
        "contract_decimals": 18,
        "contract_name": "Uniswap",
        "contract_ticker_symbol": "UNI",
        "contract_address": "0x1f9840a85d5af5bf1d1762f925bdaddc4201f984",
        "address": "0x1a9c8182c09f50c8318d769245bea52c32be35bc",
        "balance": "269634857290000000000000000",
        "total_supply": "1000000000000000000000000000",
        "block_height": 24128884
      }
    ],
    "pagination": {
      "has_more": true,
      "page_number": 0,
      "page_size": 100,
      "total_count": 386723
    }
  },
  "error": false,
  "error_message": null,
  "error_code": null
}
```

### Reading the response

- **`balance` and `total_supply`** are raw integers at the token's decimals, sent as strings. Divide one by the other for a holder's share of supply. At 18 decimals they exceed JavaScript's safe integer range, so divide them as `BigInt`s.
- **`contract_decimals`** scales a balance for display: `balance / 10^contract_decimals`.
- **`block_height`** is the block the list is from. Store it with the data so a figure can be reproduced.
- **`updated_at`** is when the response was generated, and `chain_tip_height` the chain's latest block at that time, so you can show how fresh the list is. By default the latest holders come from the last snapshot; pass `no-snapshot=true` to bypass it.
- **`pagination`**: `total_count` is the number of holders, `has_more` is `false` on the last page, and `page-size` is `100` (default) or `1000`.

### FAQ

#### How do I get all holders of a token?

Request `page-size=1000` and step `page-number` from `0` until `pagination.has_more` is `false`. The TypeScript SDK's `getTokenHoldersV2ForTokenAddress` does this for you as an async iterator.

#### How many holders does a token have?

Read `pagination.total_count` from any page. One request at the default page size costs at most `2` credits.

#### How do I get the token holders of a token on Base?

Use `base-mainnet` (or chain ID `8453`) as the chain and the token's contract address. Base is a Foundational chain, so `date` and `block-height` work there too.

#### Can I get a token's holders at a past block or date?

Yes, on the Foundational chains: pass `block-height` or `date`. On other chains those params return a `400`. **Token Holders chain support** lists both groups.

#### How do I get the top holders of a token?

Fetch every holder, then sort by `balance` (as `BigInt`) and take the first N. See [Find the top holders and whales](#find-the-top-holders-and-whales).

#### Which chains does the Token Holders API support?

Sixteen, including Ethereum, Base, Arbitrum, Polygon, BNB Smart Chain and Optimism. See **Token Holders chain support** for the full table with chain names and IDs.

#### Is the Token Holders API free?

It is on every plan, including the 14-day free trial with 1,000 credits: enough for 50,000 holders at `0.02` credits each.

#### Does it work for NFTs?

Yes. Pass an ERC-721 collection's contract address to get every address that holds at least one token in the collection.

### Related

- **Token Holders chain support**: which chains serve latest and past holders.
- **Measuring token holder concentration (Gini & HHI)**: compute concentration metrics from a full holder list.
- [Token Holders API overview](https://goldrush.dev/products/foundational-api/token-holders/): what you can build, pricing and how GoldRush compares.

#### Related guides

- [How to get token holder data](https://goldrush.dev/guides/how-to-get-token-holder-data-for-erc-20-erc-721-and-erc-1155s/)

- [How to create an NFT allowlist (whitelist)](https://goldrush.dev/guides/how-to-create-an-nft-allowlist/)

---

## Wallet PnL API

**Operation Identity:**
- Operation ID: `getWalletPnl`
- `GET /v1/{chainName}/address/{walletAddress}/pnl/`

**Role:** specialized | **Credit Cost:** 1.25 per call | **API Type:** REST | **Status:** Beta

**Use Cases:** wallets, accounting-tax-reporting, portfolio-tracking

**Chains:** eth-mainnet, base-mainnet, arbitrum-mainnet, optimism-mainnet, matic-mainnet, bsc-mainnet, avalanche-mainnet, gnosis-mainnet, linea-mainnet, unichain-mainnet (+12 more)

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS` name resolves automatically on `eth-mainnet`. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `with` | string | No | - | Comma separated list of up to 4 more addresses of the same owner. Transfers between addresses in the set are ignored, and their PnL is computed as one wallet. |
| `tokens` | string | No | - | Comma separated list of up to 100 `chainName:contractAddress` pairs to limit the result to; `chainName:native` is the chain's gas token. The wallet figures are then the sum of these tokens. |
| `quote-currency` | string | No | - | The currency to convert. Supports `USD` only. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address, lower-case. |
| `addresses` | `array` | The wallet set: the requested address first, then the `with` addresses. |
| `updated_at` | `string` | When the PnL was computed. Every call recomputes; nothing is cached. |
| `quote_currency` | `string` | The quote currency, always `USD`. |
| `chains` | `array` | The chains read. |
| `total_count` | `integer` | Transactions classified, counted once when several addresses in the set share one. |
| `total_gain_quote` | `number` | Realized plus unrealized gain, in USD. |
| `pretty_total_gain_quote` | `string` | A prettier version of `total_gain_quote` for rendering purposes. `null` when it is `null`. |
| `realized_gain_quote` | `number` | Gain realized by sales: proceeds less the FIFO cost basis and fees of what was sold, in USD. |
| `pretty_realized_gain_quote` | `string` | A prettier version of `realized_gain_quote` for rendering purposes. `null` when it is `null`. |
| `unrealized_gain_quote` | `number` | Current value of the open lots less their remaining cost, in USD. A token with no current price adds nothing. |
| `pretty_unrealized_gain_quote` | `string` | A prettier version of `unrealized_gain_quote` for rendering purposes. `null` when it is `null`. |
| `relative_total_gain_percentage` | `number` | `total_gain_quote` as a percentage of `realized_cost_basis_quote` plus `open_cost_basis_quote`. `null` when that base is 0. |
| `relative_realized_gain_percentage` | `number` | `realized_gain_quote` as a percentage of `realized_cost_basis_quote`. `null` when the base is 0. |
| `relative_unrealized_gain_percentage` | `number` | `unrealized_gain_quote` as a percentage of `open_cost_basis_quote`. `null` when the base is 0. |
| `net_invested_quote` | `number` | Remaining cost of the open lots that were bought, in USD. Tokens received from other wallets don't count. |
| `pretty_net_invested_quote` | `string` | A prettier version of `net_invested_quote` for rendering purposes. `null` when it is `null`. |
| `total_invested_quote` | `number` | Everything bought, including fees, in USD. |
| `pretty_total_invested_quote` | `string` | A prettier version of `total_invested_quote` for rendering purposes. `null` when it is `null`. |
| `realized_cost_basis_quote` | `number` | Cost basis of what was sold, in USD. |
| `pretty_realized_cost_basis_quote` | `string` | A prettier version of `realized_cost_basis_quote` for rendering purposes. `null` when it is `null`. |
| `open_cost_basis_quote` | `number` | Cost basis of what is still held and has a current price, in USD. |
| `pretty_open_cost_basis_quote` | `string` | A prettier version of `open_cost_basis_quote` for rendering purposes. `null` when it is `null`. |
| `received_external_quote` | `number` | Market value of tokens received from other wallets, in USD. |
| `pretty_received_external_quote` | `string` | A prettier version of `received_external_quote` for rendering purposes. `null` when it is `null`. |
| `sent_external_quote` | `number` | Market value of tokens sent to other wallets, in USD. A transfer out is not a sale. |
| `pretty_sent_external_quote` | `string` | A prettier version of `sent_external_quote` for rendering purposes. `null` when it is `null`. |
| `income_quote` | `number` | Airdrops, claims and protocol yield, valued at market when received, in USD. |
| `pretty_income_quote` | `string` | A prettier version of `income_quote` for rendering purposes. `null` when it is `null`. |
| `total_gas_quote` | `number` | Gas paid, in USD, each fee counted once. |
| `pretty_total_gas_quote` | `string` | A prettier version of `total_gas_quote` for rendering purposes. `null` when it is `null`. |
| `items` | `array` | One item per asset, sorted by `quote` and then `total_gain_quote`, both descending. Each wallet figure is the sum of these items. |
| `warnings` | `array` | Conditions that make a figure incomplete or approximate, such as a missing price or an incomplete history. |
| `chain_id` | `integer` | The requested chain ID eg: `1`. |
| `chain_name` | `string` | The requested chain name eg: `eth-mainnet`. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. `null` when the chain has no sync progress. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. `null` when the chain has no sync progress. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `asset_key` | `string` | The lot queue the item tracks: `native:ETH` for ETH across every ETH-gas chain, `asset:USDC` for a canonical stablecoin across chains, else `chain:contract`. |
| `contract_name` | `string` | The string returned by the `name()` method. `null` for a token the wallet no longer holds. |
| `contract_display_name` | `string` | A display-friendly name for the contract. `null` for a token the wallet no longer holds. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. `null` when no transfer names it. |
| `contract_address` | `string` | The token's contract address, lower-case. The native token is the chain's on-chain address, eg: `0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee` on eth-mainnet. `null` when the item spans several chains. |
| `contract_decimals` | `integer` | Use contract decimals to format the balance for display purposes - divide the balance by `10^{contract_decimals}`. When the item's tokens differ, the largest. |
| `logo_urls` | `object` | The contract logo URLs. `chain_logo_url` is `null` when the item spans several chains. |
| `is_native_token` | `boolean` | Indicates if every implementation is its chain's native gas token, eg: ETH on Ethereum. |
| `chain_id` | `string` | The chain ID that this item is on, eg: `1`. `null` when the item spans several chains. |
| `chain_name` | `string` | The chain name that this item is on, eg: `eth-mainnet`. `null` when the item spans several chains. |
| `implementations` | `array<object>` | Every chain and contract the item covers. |
| `balance` | `string` | b;Units held per the open lots. Use `contract_decimals` to scale this balance for display purposes. |
| `quote_rate` | `number` | The token's current price in USD. `null` when there is none. |
| `quote` | `number` | `balance` scaled by `contract_decimals`, times `quote_rate`, in USD. `null` when there is no price. |
| `pretty_quote` | `string` | A prettier version of the quote for rendering purposes. `null` when there is no price. |
| `total_gain_quote` | `number` | Realized plus unrealized gain, in USD. |
| `pretty_total_gain_quote` | `string` | A prettier version of `total_gain_quote` for rendering purposes. `null` when it is `null`. |
| `realized_gain_quote` | `number` | Gain realized by sales: proceeds less the FIFO cost basis and fees of what was sold, in USD. |
| `pretty_realized_gain_quote` | `string` | A prettier version of `realized_gain_quote` for rendering purposes. `null` when it is `null`. |
| `unrealized_gain_quote` | `number` | Current value of the open lots less their remaining cost, in USD. A token with no current price adds nothing. |
| `pretty_unrealized_gain_quote` | `string` | A prettier version of `unrealized_gain_quote` for rendering purposes. `null` when it is `null`. |
| `relative_total_gain_percentage` | `number` | `total_gain_quote` as a percentage of `realized_cost_basis_quote` plus `open_cost_basis_quote`. `null` when that base is 0. |
| `relative_realized_gain_percentage` | `number` | `realized_gain_quote` as a percentage of `realized_cost_basis_quote`. `null` when the base is 0. |
| `relative_unrealized_gain_percentage` | `number` | `unrealized_gain_quote` as a percentage of `open_cost_basis_quote`. `null` when the base is 0. |
| `net_invested_quote` | `number` | Remaining cost of the open lots that were bought, in USD. Tokens received from other wallets don't count. |
| `pretty_net_invested_quote` | `string` | A prettier version of `net_invested_quote` for rendering purposes. `null` when it is `null`. |
| `total_invested_quote` | `number` | Everything bought, including fees, in USD. |
| `pretty_total_invested_quote` | `string` | A prettier version of `total_invested_quote` for rendering purposes. `null` when it is `null`. |
| `realized_cost_basis_quote` | `number` | Cost basis of what was sold, in USD. |
| `pretty_realized_cost_basis_quote` | `string` | A prettier version of `realized_cost_basis_quote` for rendering purposes. `null` when it is `null`. |
| `open_cost_basis_quote` | `number` | Cost basis of what is still held and has a current price, in USD. |
| `pretty_open_cost_basis_quote` | `string` | A prettier version of `open_cost_basis_quote` for rendering purposes. `null` when it is `null`. |
| `received_external_quote` | `number` | Market value of tokens received from other wallets, in USD. |
| `pretty_received_external_quote` | `string` | A prettier version of `received_external_quote` for rendering purposes. `null` when it is `null`. |
| `sent_external_quote` | `number` | Market value of tokens sent to other wallets, in USD. A transfer out is not a sale. |
| `pretty_sent_external_quote` | `string` | A prettier version of `sent_external_quote` for rendering purposes. `null` when it is `null`. |
| `income_quote` | `number` | Airdrops, claims and protocol yield, valued at market when received, in USD. |
| `pretty_income_quote` | `string` | A prettier version of `income_quote` for rendering purposes. `null` when it is `null`. |
| `total_gas_quote` | `number` | Gas paid, in USD, each fee counted once. |
| `pretty_total_gas_quote` | `string` | A prettier version of `total_gas_quote` for rendering purposes. `null` when it is `null`. |

### Warning Fields

| Field | Type | Description |
|-------|------|-------------|
| `code` | `string` | One of `missing_price`, `going_short`, `incomplete_history`, `unclassified`, `held_in_protocol`, `in_transit`, `balance_mismatch`, `nft_excluded`, `loans_untracked`. |
| `message` | `string` | What happened, in words. |
| `asset_key` | `string` | The item the warning concerns, or `null`. |
| `chain_name` | `string` | The chain of the transaction the warning concerns, or `null`. |
| `tx_hash` | `string` | The hash of the transaction the warning concerns, or `null`. |


**Credit Cost:** 1.25 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** PnL is computed by FIFO lot matching over the wallet's full transaction history, priced at the daily historical rate of each transfer. Swaps are buys and sells; tokens received from another wallet start a lot at the market rate but never count as invested; airdrops and claims are income at market; a transfer out is not a sale; gas is shared over the transaction's trading legs.

Every call recomputes from the full history; nothing is cached. The computation stops after `50` seconds: a wallet that needs longer, or has more than `5,000` transactions on the chain or more than `10,000` in all, is answered with a `422`. Retrying won't help.

Each call costs `1.25` credits, however much history the wallet has. A call stopped at a limit (`422`) is charged; other errors are not.

Only `USD` is supported. NFTs are not counted. Lending positions and tokens deposited in a protocol are flagged in `warnings` rather than valued.

`with` adds up to 4 more addresses of the same owner (5 in all); transfers between them are ignored.

ENS names resolve on `eth-mainnet`.

For PnL across chains in one call, use [Get multichain wallet PnL](https://goldrush.dev/docs/api-reference/foundational-api/cross-chain/get-allchains-pnl/).

### What the Wallet PnL API returns

The Wallet PnL API returns a wallet's realized, unrealized and total profit and loss in USD on one chain, computed by FIFO lot matching over the wallet's full transaction history. Alongside the totals you get what they are made of: cost basis, amount invested, income from airdrops and yield, gas fees, and value sent to and received from other wallets. Then there's one row per token with the same figures, the amount still held and its current price.

Use it for portfolio trackers, trader leaderboards and copy-trading screens, wallet scoring, and tax and accounting previews. For the same figures across every chain a wallet uses, call **Get multichain wallet PnL** instead.

### Get a wallet's realized and unrealized PnL

```bash cURL
curl -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/eth-mainnet/address/0x6b03fb0a9e97cd403775f72f96efa9b9c9a3393b/pnl/"
```

```python Python
import os
import requests

url = "https://api.covalenthq.com/v1/eth-mainnet/address/0x6b03fb0a9e97cd403775f72f96efa9b9c9a3393b/pnl/"
headers = {"Authorization": f"Bearer {os.environ['GOLDRUSH_API_KEY']}"}

resp = requests.get(url, headers=headers, timeout=90)
resp.raise_for_status()
pnl = resp.json()["data"]

print(f"total {pnl['pretty_total_gain_quote']} = realized {pnl['pretty_realized_gain_quote']} + unrealized {pnl['pretty_unrealized_gain_quote']}")
for row in pnl["items"][:10]:
    print(row["contract_ticker_symbol"], row["pretty_total_gain_quote"])
```

```javascript JavaScript
const url =
  "https://api.covalenthq.com/v1/eth-mainnet/address/0x6b03fb0a9e97cd403775f72f96efa9b9c9a3393b/pnl/";
const res = await fetch(url, {
  headers: { Authorization: `Bearer ${process.env.GOLDRUSH_API_KEY}` },
  signal: AbortSignal.timeout(90_000),
});
if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
const { data } = await res.json();

console.log(`total ${data.pretty_total_gain_quote} = realized ${data.pretty_realized_gain_quote} + unrealized ${data.pretty_unrealized_gain_quote}`);
for (const row of data.items.slice(0, 10)) console.log(row.contract_ticker_symbol, row.pretty_total_gain_quote);
```

The request is synchronous and recomputes from the full history on every call, so give the client a timeout of 90 seconds. An ENS name works in place of the address on `eth-mainnet`.

### PnL for specific tokens

Pass `tokens` as comma-separated `chainName:contractAddress` pairs (up to 100) to limit the rows to those tokens. Use `chainName:native` for the chain's gas token. The wallet totals are then the sum of just those rows:

```bash
curl -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/eth-mainnet/address/0x6b03fb0a9e97cd403775f72f96efa9b9c9a3393b/pnl/?tokens=eth-mainnet:native,eth-mainnet:0xdac17f958d2ee523a2206206994597c13d831ec7"
```

### Combine several wallets of one owner

Pass up to four more addresses in `with` (five in all, counting the one in the path). The set is treated as one wallet: transfers between its addresses are ignored rather than counted as sales or receipts, and a transaction two of them share is counted once.

```bash
curl -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/base-mainnet/address/0xFIRST_ADDRESS/pnl/?with=0xSECOND_ADDRESS,0xTHIRD_ADDRESS"
```

### How profit and loss is calculated

Every transfer in the history is priced at its day's historical USD rate and given a treatment by its type. Then sales are matched to the oldest open lots first (FIFO):

| Transfer | Treatment |
|---|---|
| Buy (tokens in for tokens out) | A new lot at the price paid plus its share of gas. Counts toward `total_invested_quote`, and toward `net_invested_quote` while it is open. |
| Sell | Closes the oldest lots first. Realized gain = proceeds − (lot cost + fees). |
| Received from another wallet | A lot at the market price. Counts toward `received_external_quote`, never toward `net_invested_quote`. |
| Sent to another wallet | The lots leave at their cost. No gain is realized: a transfer out is not a sale. Counts toward `sent_external_quote`. |
| Airdrop or claim | Income at market value (`income_quote`), and a lot at that value. |
| Transfer between wallets in the set | Ignored. |
| Gas | Shared equally over the transaction's buys, sells and claims. With none, the gas is a realized loss. |
| Wrap and unwrap (ETH ↔ WETH) | The lots move between the two with their cost. |
| Bridge out and in | The lots move with their cost and come out on the destination chain. |
| Protocol deposit and withdrawal | The lots move into the protocol and back. A withdrawal above the deposit is income. |

Unrealized gain is the current value of the open lots (`quote`: `balance` scaled by `contract_decimals`, times `quote_rate`) minus their remaining cost. Every item satisfies `total_gain_quote = realized_gain_quote + unrealized_gain_quote`, and every wallet figure is the sum of its items. No figure is rounded.

### Reading the response

- **`total_gain_quote`, `realized_gain_quote`, `unrealized_gain_quote`** are in USD, like every field ending in `_quote`, and each has a formatted `pretty_` twin (`pretty_total_gain_quote`). The `relative_…_percentage` fields divide each gain by its cost basis, and are `null` when the basis is 0.
- **`realized_cost_basis_quote`** is the cost of what was sold. **`open_cost_basis_quote`** is the cost of what is still held and has a current price. **`total_gas_quote`** is the gas paid.
- **`items`** has one item per asset, sorted by current value (`quote`) and then `total_gain_quote`, both descending. Each carries the token fields the balances endpoints use (`contract_name`, `contract_ticker_symbol`, `contract_address`, `contract_decimals`, `logo_urls`, `is_native_token`, `chain_id`, `chain_name`), and `balance` is the amount held per the open lots, as an integer string in the token's smallest unit. The native token's `contract_address` is the chain's on-chain address (`0xeeee…eeee` on Ethereum). `asset_key` names the lot queue the item tracks: `native:ETH` for ETH, `asset:USDC` for a canonical stablecoin, else `chain:contract`.
- **`total_count`** is how many transactions were classified, and `chains` lists the chains read. As on the other single-chain endpoints, `chain_id`, `chain_name`, `chain_tip_height` and `chain_tip_signed_at` describe the chain.
- **`warnings`** list what makes a figure incomplete. Each has a `code`, a `message`, the `asset_key` it concerns, and the `chain_name` and `tx_hash` of the transaction that caused it (`null` when no single transaction did):

| Code | Meaning |
|---|---|
| `missing_price` | A transfer had no historical price and counts at $0, or a held token has no current price and adds no unrealized gain. |
| `incomplete_history` | Tokens left the wallet that the history never brought in. |
| `going_short` | More was sold than the history shows bought. |
| `balance_mismatch` | The open lots and the wallet's actual balance differ by more than 1%. |
| `unclassified` | Transactions GoldRush couldn't classify, treated by their shape. |
| `held_in_protocol` | Tokens deposited in a protocol, not valued. |
| `in_transit` | Tokens bridged out that haven't arrived. |
| `loans_untracked` | Borrowed tokens: counted as received, not as debt. |
| `nft_excluded` | NFT transfers, which aren't counted. |

### Limits and errors

A wallet with more than `5,000` transactions on the chain, or too much history to compute in one request, is answered with a `422` and no partial result. Retrying won't help, and neither does `tokens`: the whole history is read before the rows are filtered. Only `quote-currency=USD` is supported. A chain the PnL engine doesn't read is a `400` (`Chain {name} does not support PnL`). Errors use the standard **error envelope**:

```json
{
  "data": null,
  "error": true,
  "error_message": "More than 5000 transactions on eth-mainnet; too large to compute in one request",
  "error_code": 422
}
```

### FAQ

#### How do I get the profit and loss of a crypto wallet?

Call `GET /v1/{chainName}/address/{walletAddress}/pnl/` for one chain, or **`/v1/allchains/address/{walletAddress}/pnl/`** for every chain the wallet uses. Each response has the wallet's realized, unrealized and total gain in USD, and one row per token.

#### What is the difference between realized and unrealized PnL?

Realized PnL comes from what the wallet sold: proceeds minus the cost of the lots sold, and fees. Unrealized PnL comes from what it still holds: current value minus the remaining cost of those lots. `total_gain_quote` is the sum of the two.

#### Which cost basis method does the Wallet PnL API use?

FIFO (first in, first out): a sale closes the wallet's oldest open lots first. Each lot's cost is the USD price on the day it was acquired, plus its share of gas.

#### Are gas fees included in PnL?

Yes. Gas is split equally across a transaction's buys, sells and claims, and added to their cost or deducted from their proceeds. Gas on a transaction with no trades, such as an approval, is a realized loss. `total_gas_quote` is the gas paid in USD.

#### Do transfers to another wallet count as a sale?

No. Tokens sent to another wallet leave the books at their cost and realize no gain; their market value is in `sent_external_quote`. To treat several addresses as one wallet, so transfers between them are ignored, pass them in `with`.

#### How are airdrops and staking rewards treated?

As income at their market value when received (`income_quote`). They also start a lot at that value, so a later sale realizes only the change in price.

#### Why did I get a 422?

The wallet has more than 5,000 transactions on the chain, or too much history to compute in one request. PnL is computed from the full history on every call, with no partial results, so retrying returns the same error.

#### Which chains does the Wallet PnL API support?

22 EVM chains: Ethereum, Base, Arbitrum, Optimism, Polygon, BNB Smart Chain, Avalanche, Gnosis, Linea, Unichain, World Chain, Mantle, Taiko, Berachain, MegaETH, Plasma, Robinhood Chain, Arc, Sonic, HyperEVM, Monad and ADI Chain. Other chains return a `400`.

### Related

- **Get multichain wallet PnL**: the same figures across every chain a wallet uses, in one call.
- **Get historical token prices**: the daily prices the cost basis is built on.

---

# Enhanced Bitcoin Support

GoldRush offers production-grade Bitcoin data for wallets, tax tools, explorers, and analytics. We operate dedicated Bitcoin node infrastructure and index the chain from the genesis block to ensure complete, accurate balance and transaction history.

### Key Concepts
- **Hierarchical Deterministic (HD) Wallet** refers to a wallet that generates all of its keys and addresses from a single source (e.g. a seed phrase). These keys and addresses can be organized into a tree (hierarchial) and are always generated the same way (deterministic). 
- **Extended public keys** (e.g., `xpub...`, `ypub...`, `zpub...`) are HD address-level public keys used to derive many child receive addresses.
- **Non-HD addresses or child addresses** follow different standards:
    - **BIP44 Legacy, P2PKH**: addresses typically start with `1`, derived path `m/44'/0'/...`
    - **BIP49 Nested SegWit, P2SH-P2WPKH**: addresses typically start with `3`, derived path `m/49'/0'/...`
    - **BIP84 Native SegWit, P2WPKH/bech32**: addresses typically start with `bc1`, derived path `m/84'/0'/...`
    - **BIP86 Taproot, P2TR**: addresses typically start with `bc1p`, derived path `m/86'/0'/...`

For an excellent resource to understand HD wallets and derivation paths, see: [Learn Me A Bitcoin - HD Wallets](https://learnmeabitcoin.com/technical/keys/hd-wallets/)

### Capabilities

- **Full-chain ingestion**: Dedicated node and indexers ingest all Bitcoin transactions from genesis for complete historical coverage.
- **Extensive HD wallet derivation scans (gap limit 20)**: We continue to derive child addresses until encountering 20 consecutive child addresses with zero balance and no transaction history.
- **Support multiple child address formats**: Includes BIP44 Legacy, BIP49 Nested SegWit, BIP84 Native SegWit.
- **Spot and historical balances for non-HD/child addresses**: Includes current and historical **fiat price** conversions.
- **Spot balances for derived child addresses from HD wallet addresses (xpub/ypub/zpub)**: Includes spot balances, fiat prices and 24hr deltas.
- **Historical transactions for non-HD addresses**: Retrieve time-ordered transactions for a Bitcoin address for statements, tax, and activity feed workflows.

### API endpoints

- [Get Bitcoin balances for HD address](https://goldrush.dev/docs/api-reference/foundational-api/balances/get-bitcoin-balances-for-hd-address/)
- [Get Bitcoin balance for non-HD address](https://goldrush.dev/docs/api-reference/foundational-api/balances/get-bitcoin-balance-for-address/)
- [Get historical Bitcoin balance for non-HD address](https://goldrush.dev/docs/api-reference/foundational-api/balances/get-historical-bitcoin-balance-for-address/)
- [Get transactions for Bitcoin non-HD address](https://goldrush.dev/docs/api-reference/foundational-api/transactions/get-transactions-for-bitcoin-address/)
