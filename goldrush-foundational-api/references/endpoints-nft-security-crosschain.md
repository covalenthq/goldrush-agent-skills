---
title: "NFT, Security & Cross-Chain Endpoints (goldrush-foundational-api skill reference)"
description: "NFT, Security & Cross-Chain Endpoints: a reference file of the goldrush-foundational-api Agent Skill, generated from the GoldRush docs for AI agents."
---

## NFT Token Ownership API

**Operation Identity:**
- Operation ID: `checkOwnershipInNftForSpecificTokenId`
- `GET /v1/{chainName}/address/{walletAddress}/collection/{collectionContract}/token/{tokenId}/`

**Role:** specialized | **Credit Cost:** 1 per call | **API Type:** REST

**Chains:** eth-mainnet, matic-mainnet, base-mainnet, bsc-mainnet, gnosis-mainnet, optimism-mainnet

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |
| `collectionContract` | string | Yes | The requested collection address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |
| `tokenId` | string | Yes | The requested token ID. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `address` | `string` | The requested address. |
| `collection` | `string` | The requested collection. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. Supported on all Foundational Chains. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `token_id` | `string` | b;The token's id. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `last_transfered_at` | `string` |  |
| `balance` | `string` | b;Nft balance. |
| `balance_24h` | `string` |  |
| `type` | `string` |  |
| `nft_data` | `object` |  |


**Credit Cost:** 1 per call

**Processing:** Batch

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

#### Related guides

- [How to verify NFT ownership in a collection](https://goldrush.dev/guides/how-to-verify-nft-ownership-in-a-collection/)

---

## NFT Ownership Check API

**Operation Identity:**
- Operation ID: `checkOwnershipInNft`
- `GET /v1/{chainName}/address/{walletAddress}/collection/{collectionContract}/`

**Role:** specialized | **Credit Cost:** 1 per call | **API Type:** REST

**Chains:** eth-mainnet, matic-mainnet, base-mainnet, optimism-mainnet, bsc-mainnet, gnosis-mainnet

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |
| `collectionContract` | string | Yes | The requested collection address. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `traits-filter` | string | No | - | Filters NFTs based on a specific trait. If this filter is used, the API will return all NFTs with the specified trait. Must be used with "values-filter", is case-sensitive, and requires proper URL encoding. |
| `values-filter` | string | No | - | Filters NFTs based on a specific trait value. If this filter is used, the API will return all NFTs with the specified trait value. Must be used with "traits-filter", is case-sensitive, and requires proper URL encoding. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `address` | `string` | The requested address. |
| `collection` | `string` | The requested collection. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. Supported on all Foundational Chains. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `token_id` | `string` | b;The token's id. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `last_transfered_at` | `string` |  |
| `balance` | `string` | b;Nft balance. |
| `balance_24h` | `string` |  |
| `type` | `string` |  |
| `nft_data` | `object` |  |


**Credit Cost:** 1 per call

**Processing:** Batch

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

#### Related guides

- [How to verify NFT ownership in a collection](https://goldrush.dev/guides/how-to-verify-nft-ownership-in-a-collection/)

- [How to create an NFT allowlist (whitelist)](https://goldrush.dev/guides/how-to-create-an-nft-allowlist/)

---

## NFT Wallet API

**Operation Identity:**
- Operation ID: `getNftsForAddress`
- `GET /v1/{chainName}/address/{walletAddress}/balances_nft/`

**Role:** primary | **Credit Cost:** 1 per call | **API Type:** REST

**Chains:** eth-mainnet, matic-mainnet, bsc-mainnet, arbitrum-mainnet, optimism-mainnet, base-mainnet, mantle-mainnet, linea-mainnet, zksync-mainnet, gnosis-mainnet (+2 more)

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `no-spam` | boolean | No | - | If `true`, the suspected spam tokens are removed. Supported on all Foundational Chains. |
| `no-nft-asset-metadata` | boolean | No | - | If `true`, the response shape is limited to a list of collections and token ids, omitting metadata and asset information. Helpful for faster response times and wallets holding a large number of NFTs. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `address` | `string` | The requested address. |
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `chain_tip_height` | `integer` | The latest block height of the blockchain at the time this response was provided. |
| `chain_tip_signed_at` | `string` | The timestamp of the latest signed block at the time this response was provided. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `is_spam` | `boolean` | Denotes whether the token is suspected spam. Supported on all Foundational Chains. |
| `last_transfered_at` | `string` | The timestamp when the token was transferred. |
| `block_height` | `integer` | The height of the block. |
| `balance` | `string` | b;The asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `balance_24h` | `string` | b;The 24h asset balance. Use `contract_decimals` to scale this balance for display purposes. |
| `type` | `string` |  |
| `floor_price_quote` | `number` | The current floor price converted to fiat in `quote-currency`. The floor price is determined by the last minimum sale price within the last 30 days across all the supported markets where the collection is sold on. |
| `pretty_floor_price_quote` | `string` | A prettier version of the floor price quote for rendering purposes. |
| `floor_price_native_quote` | `number` | The current floor price in native currency. The floor price is determined by the last minimum sale price within the last 30 days across all the supported markets where the collection is sold on. |
| `nft_data` | `array<object>` |  |


**Credit Cost:** 1 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

#### Related guides

- [What is an NFT API? A developer's guide](https://goldrush.dev/guides/navigating-nft-apis-a-comprehensive-introduction/)

---

## Token Approvals API

**Operation Identity:**
- Operation ID: `getApprovals`
- `GET /v1/{chainName}/approvals/{walletAddress}/`
- SDK: `SecurityService.getApprovals()`

**Role:** primary | **Credit Cost:** 2 per call | **API Type:** REST

**Chains:** All supported chains

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chainName` | string | Yes | The chain name eg: `eth-mainnet`. |
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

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
| `token_address` | `string` | The address for the token that has approvals. |
| `token_address_label` | `string` | The name for the token that has approvals. |
| `ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_decimals` | `integer` | Use contract decimals to format the token balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `logo_url` | `string` | The contract logo URL. |
| `quote_rate` | `number` | The exchange rate for the requested quote currency. |
| `balance` | `string` | b;Wallet balance of the token. |
| `balance_quote` | `number` | Value of the wallet balance of the token. |
| `pretty_balance_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `value_at_risk` | `string` | Total amount at risk across all spenders. |
| `value_at_risk_quote` | `number` | Value of total amount at risk across all spenders. |
| `pretty_value_at_risk_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `spenders` | `array<object>` | Contracts with non-zero approvals for this token. |


**Credit Cost:** 2 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

---

## Address Activity API

**Operation Identity:**
- Operation ID: `getAddressActivity`
- `GET /v1/address/{walletAddress}/activity/`
- SDK: `AllChainsService.getAddressActivity()`

**Role:** primary | **Credit Cost:** 0.5 per call | **API Type:** REST


### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `walletAddress` | string | Yes | The requested wallet address. Passing in an `ENS`, `RNS`, `Lens Handle`, or an `Unstoppable Domain` resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `testnets` | boolean | No | - | Set to true to include testnets with activity in the response. By default, it's set to `false` and only returns mainnet activity. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `updated_at` | `string` | The timestamp when the response was generated. Useful to show data staleness to users. |
| `address` | `string` | The requested address. |
| `items` | `array` | List of response items. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `extends` | `object` |  |
| `first_seen_at` | `string` | The timestamp when the address was first seen on the chain. |
| `last_seen_at` | `string` | The timestamp when the address was last seen on the chain. |


**Credit Cost:** 0.5 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

---

## Multichain Wallet Balance API

**Operation Identity:**
- Operation ID: `getTokenBalances`
- `GET /v1/allchains/address/{walletAddress}/balances/`
- SDK: `AllChainsService.getMultiChainBalances()`

**Role:** specialized | **Credit Cost:** 2.5 per call | **API Type:** REST

**Use Cases:** wallets, accounting-tax-reporting, portfolio-tracking

**Chains:** All supported chains

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `walletAddress` | string | Yes | The requested address. Domain names (e.g. `demo.eth`) NOT supported. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `chains` | string | No | all | Comma separated list of chain names or IDs to retrieve token balances from. Defaults to all foundational chains. |
| `limit` | integer | No | max | Number of token balances to return per page, up to the default max of 100 items. |
| `before` | string | No | - | Pagination cursor pointing to fetch token balances before a certain point. |
| `cutoff-timestamp` | integer | No | - | UNIX timestamp to retrieve the balance snapshot from the nearest block before the specified cutoff time. |
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, `GBP`, `BTC` and `ETH`. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `updated_at` | `string` | Timestamp for when the data was last updated. |
| `cursor_before` | `string` | Pagination cursor pointing to the previous page. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `items` | `array` | List of token balances returned by the API. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `contract_decimals` | `integer` | Use contract decimals to format the balance for display purposes - divide the balance by `10^{contract_decimals}`. |
| `contract_name` | `string` | The string returned by the `name()` method. |
| `contract_ticker_symbol` | `string` | The ticker symbol for this contract. This field is set by a developer and non-unique across a network. |
| `contract_address` | `string` | Use the relevant `contract_address` to lookup prices, logos, token transfers, etc. |
| `contract_display_name` | `string` | A display-friendly name for the contract. |
| `supports_erc` | `array<string>` | A list of supported standard ERC interfaces, eg: `ERC20` and `ERC721`. |
| `logo_urls` | `object` | The contract logo URLs. |
| `last_transferred_at` | `string` | The timestamp when the token was transferred. |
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
| `chain_id` | `integer` | The chain ID that this balance is on. eg: `1`. |
| `chain_name` | `string` | The chain name that this balance is on. eg: `eth-mainnet`. |
| `chain_display_name` | `string` | A display-friendly name for the chain. |


**Credit Cost:** 2.5 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** Base cost is `2.5` credits (including requests that return with status `200` but no items) for the first page.

Subsequent pages cost `1` credit.

All EVM chains are supported. When no chains are specified, the [Foundational Chains](https://goldrush.dev/chains/) are passed as default.

Domain names (e.g. `demo.eth`) are not supported.

The UNIX `cutoff-timestamp` retrieves the token balance snapshot from the nearest block before the specified timestamp.

Balances presented in descending order of the fiat quote value for most major tokens. Minor tokens may be presented in descending order of their `last_transferred_at` timestamp.

Rebasing tokens (e.g. stETH, aTokens, cTokens) are supported on [Foundational Chains](https://goldrush.dev/docs/chains/overview/#foundational-chains).

#### Related guides

- [How to build a multi-chain crypto portfolio tracker with the GoldRush API](https://goldrush.dev/guides/building-a-web3-portfolio-tracker-with-the-covalent-api/)

---

## Multichain Wallet PnL API

**Operation Identity:**
- Operation ID: `getMultiChainWalletPnl`
- `GET /v1/allchains/address/{walletAddress}/pnl/`

**Role:** specialized | **Credit Cost:** 3 per call | **API Type:** REST | **Status:** Beta

**Use Cases:** wallets, accounting-tax-reporting, portfolio-tracking

**Chains:** eth-mainnet, base-mainnet, arbitrum-mainnet, optimism-mainnet, matic-mainnet, bsc-mainnet, avalanche-mainnet, gnosis-mainnet, linea-mainnet, unichain-mainnet (+12 more)

### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `walletAddress` | string | Yes | The requested address. Passing in an `ENS` name resolves automatically. |

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `chains` | string | No | every | Comma separated list of up to 25 chain names or IDs to compute PnL on. Defaults to every supported chain the wallet has activity on. |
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


**Credit Cost:** 3 per call

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** By default, every supported chain the wallet has activity on is read; `chains` narrows it (up to `25`).

PnL is computed by FIFO lot matching over the wallet's full transaction history, priced at the daily historical rate of each transfer. Swaps are buys and sells; tokens received from another wallet start a lot at the market rate but never count as invested; airdrops and claims are income at market; a transfer out is not a sale; gas is shared over the transaction's trading legs.

Every call recomputes from the full history; nothing is cached. The computation stops after `50` seconds: a wallet that needs longer, or has more than `5,000` transactions on one chain or more than `10,000` in all, is answered with a `422`. Retrying won't help.

Each call costs `3` credits, however many chains the wallet is on. A call stopped at a limit (`422`) is charged; other errors are not.

Only `USD` is supported. NFTs are not counted. Lending positions and tokens deposited in a protocol are flagged in `warnings` rather than valued.

`with` adds up to 4 more addresses of the same owner (5 in all); transfers between them are ignored.

For one chain only, use [Get wallet PnL for address](https://goldrush.dev/docs/api-reference/foundational-api/balances/get-wallet-pnl-for-address/).

### What the Multichain Wallet PnL API returns

The Multichain Wallet PnL API returns a wallet's realized, unrealized and total profit and loss in USD across every chain it uses, in one call. It finds the chains from the wallet's activity, reads the full history on each, and matches lots FIFO across all of them. So a token bought on one chain and sold on another keeps its cost basis.

The response has the same fields as **Get wallet PnL for address**, with `chains` listing the chains read. **How profit and loss is calculated** explains the rules.

### Get a wallet's PnL across all chains

```bash cURL
curl -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/allchains/address/0xa4b7bbe1e822a74248b7766ee5f90d258b9dc8da/pnl/"
```

```python Python
import os
import requests

url = "https://api.covalenthq.com/v1/allchains/address/0xa4b7bbe1e822a74248b7766ee5f90d258b9dc8da/pnl/"
headers = {"Authorization": f"Bearer {os.environ['GOLDRUSH_API_KEY']}"}

resp = requests.get(url, headers=headers, timeout=90)
resp.raise_for_status()
pnl = resp.json()["data"]

print("chains read:", ", ".join(pnl["chains"]))
print(f"total {pnl['pretty_total_gain_quote']} = realized {pnl['pretty_realized_gain_quote']} + unrealized {pnl['pretty_unrealized_gain_quote']}")
```

```javascript JavaScript
const url =
  "https://api.covalenthq.com/v1/allchains/address/0xa4b7bbe1e822a74248b7766ee5f90d258b9dc8da/pnl/";
const res = await fetch(url, {
  headers: { Authorization: `Bearer ${process.env.GOLDRUSH_API_KEY}` },
  signal: AbortSignal.timeout(90_000),
});
if (!res.ok) throw new Error(`${res.status} ${await res.text()}`);
const { data } = await res.json();

console.log("chains read:", data.chains.join(", "));
console.log(`total ${data.pretty_total_gain_quote} = realized ${data.pretty_realized_gain_quote} + unrealized ${data.pretty_unrealized_gain_quote}`);
```

### Choose the chains

By default every supported chain the wallet has activity on is read. Pass `chains` (names or IDs, up to 25) to read only those:

```bash
curl -H "Authorization: Bearer $GOLDRUSH_API_KEY" \
  "https://api.covalenthq.com/v1/allchains/address/0x6b03fb0a9e97cd403775f72f96efa9b9c9a3393b/pnl/?chains=eth-mainnet,base-mainnet,arbitrum-mainnet"
```

A chain name that doesn't exist is a `404`, and a chain the PnL engine doesn't read is a `400` (`Chain {name} does not support PnL`).

### How assets are grouped across chains

Rows are keyed by `asset_key`, the lot queue they track:

- **`native:ETH`**: ETH on every chain that uses it for gas (Ethereum, Base, Arbitrum, Optimism and the rest) is one row. ETH bridged from Ethereum to Base keeps its cost basis.
- **`asset:USDC`** (and the other canonical stablecoins): one row across chains.
- **`chain:contract`**: any other token, one row per chain.

When an item spans several chains, `chain_id`, `chain_name`, `contract_address` and `logo_urls.chain_logo_url` are `null`, and `implementations` lists each chain (`chain_id`, `chain_name`) and contract it covers.

### Combine wallets across chains

Pass up to four more addresses in `with` (five in all). They're treated as one owner on every chain, so transfers between them are ignored, and a transaction two of them share is counted once.

### Limits and errors

A wallet with more than `5,000` transactions on any one chain, more than `10,000` in all, or too much history to compute in one request is answered with a `422` and no partial result. For a wallet that big, call **Get wallet PnL for address** chain by chain, or pass fewer `chains`.

```json
{
  "data": null,
  "error": true,
  "error_message": "More than 10000 transactions; too large to compute in one request",
  "error_code": 422
}
```

### FAQ

#### How do I get a wallet's PnL across all chains?

Call `GET /v1/allchains/address/{walletAddress}/pnl/`. It finds the chains the wallet has used, reads each one's history, and returns a single realized, unrealized and total figure in USD, with one row per asset.

#### Does bridging break the cost basis?

No. Bridged tokens move with their cost and come out on the destination chain, and ETH and the canonical stablecoins are each one row across chains. A bridge that leaves but hasn't arrived raises an `in_transit` warning.

#### Which chains are included?

By default, every one of the 22 supported EVM chains the wallet has activity on. Pass `chains` to choose them; `data.chains` lists the chains read.

#### Why is the multichain call slower than one chain?

It reads every chain's full history before answering, and recomputes on every call. For very active wallets, the single-chain endpoint or a shorter `chains` list stays under the 10,000-transaction and 50-second limits.

### Related

- **Get wallet PnL for address**: one chain, with how PnL is calculated and every field explained.
- **Get address activity**: the chains a wallet has used.

---

## Cross-Chain Transaction History API

**Operation Identity:**
- Operation ID: `getTransactions`
- `GET /v1/allchains/transactions/`
- SDK: `AllChainsService.getMultiChainMultiAddressTransactions()`

**Role:** specialized | **Credit Cost:** 0.25 per item | **API Type:** REST

**Use Cases:** wallets, portfolio-tracking, audit-compliance-forensics, accounting-tax-reporting

**Chains:** All supported chains

### Query Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `chains` | string | No | all | Comma separated list of chain names or IDs to retrieve transactions from. Defaults to all foundational chains. |
| `addresses` | string | No | - | Comma separated list of addresses for which transactions are fetched. |
| `limit` | integer | No | max | Number of transactions to return per page, up to the default max of 100 items. |
| `before` | string | No | - | Pagination cursor pointing to fetch transactions before a certain point. |
| `after` | string | No | - | Pagination cursor pointing to fetch transactions after a certain point. |
| `with-logs` | boolean | No | - | Whether to include raw logs in the response. |
| `with-decoded-logs` | boolean | No | - | Whether to include decoded logs in the response. |
| `quote-currency` | string | No | - | The currency to convert. Supports `USD`, `CAD`, `EUR`, `SGD`, `INR`, `JPY`, `VND`, `CNY`, `KRW`, `RUB`, `TRY`, `NGN`, `ARS`, `AUD`, `CHF`, `GBP`, `BTC` and `ETH`. |
| `with-input-data` | boolean | No | - | Whether to include each transaction's input data, which is returned as `input_data.method_id`. Unlike the single-transaction endpoint this never returns a `501`: transactions from chains that do not support input data are returned without the field. Costs an extra `0.05` credits/item. |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `updated_at` | `string` | Timestamp for when the data was last updated. |
| `cursor_before` | `string` | Pagination cursor pointing to the previous page. |
| `cursor_after` | `string` | Pagination cursor pointing to the next page. |
| `quote_currency` | `string` | The requested quote currency eg: `USD`. |
| `items` | `array` | List of transactions returned by the API. |

### Item Fields

| Field | Type | Description |
|-------|------|-------------|
| `block_height` | `integer` | The height of the block. |
| `block_signed_at` | `string` | The signed block timestamp in UTC. |
| `block_hash` | `string` | The hash of the block. Use it to remove transactions from blocks that are reorged. |
| `tx_hash` | `string` | The transaction hash. |
| `tx_offset` | `integer` | The offset is the position of the tx in the block. |
| `miner_address` | `string` | The address of the miner who mined the block. |
| `from_address` | `string` |  |
| `to_address` | `string` | The recipient's wallet address. |
| `value` | `string` | b;The value of the transaction in wei. |
| `value_quote` | `number` | The value attached in `quote-currency` to this tx. |
| `pretty_value_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `gas_offered` | `integer` | The gas offered for the transaction. |
| `gas_spent` | `integer` | The gas actually spent by the transaction. |
| `gas_price` | `integer` | The gas price at the time of this tx in wei. |
| `gas_quote` | `number` | The gas spent in `quote-currency` denomination. |
| `pretty_gas_quote` | `string` | A prettier version of the quote for rendering purposes. |
| `gas_quote_rate` | `number` | The native gas exchange rate for the requested `quote-currency`. |
| `fees_paid` | `string` | b;The total transaction fees (`gas_price` * `gas_spent`) paid for this tx, denoted in wei. |
| `gas_metadata` | `object` | The requested chain native gas token metadata. |
| `successful` | `boolean` | Indicated whether the transaction was successful or failed. |
| `chain_id` | `string` | The chain ID of the blockchain where the transaction occurred. |
| `chain_name` | `string` | The chain name of the blockchain where the transaction occurred. |
| `explorers` | `array<object>` | The block explorer links for this transaction. |
| `log_events` | `array<object>` | Event logs generated by the transaction. |
| `input_data` | `object` | The transaction's input data. Only present when `with-input-data=true` is passed, and only on the chains that support it; transactions from unsupported chains in the same response omit it. |


**Credit Cost:** 0.25 per item

**Processing:** Realtime

> **Tip:** Estimate your monthly cost for this API using the **Pricing Calculator**.

> **Note:** Base cost is `0.1` credits (e.g. requests that return with status `200` but no items).

Calls without logs cost `0.1` credits/item.

Calls `with-logs` costs `0.2` credits/item.

Calls `with-decoded-logs` costs `0.25` credits/item.

This Multichain & Multiaddress Transactions API is supported across all EVM chains. When no chains are specified, the [Foundational Chains](https://goldrush.dev/chains/) are passed as default.

Domain names (e.g. `demo.eth`) are not supported.

---
