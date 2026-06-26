# Chains

Chain information endpoints

```php
$chainsApi = $client->getChainsApi();
```

## Class Name

`ChainsApi`


# Get Chains

Returns information about Cross-Chain Interoperability Protocol (CCIP) chains across different blockchain families (EVM, Solana, Aptos)

```php
function getChains(
    string $environment,
    ?string $chainId = null,
    ?string $selector = null,
    ?string $internalId = null,
    ?string $outputKey = OutputKey::CHAINID,
    ?string $enrichFeeTokens = EnrichFeeTokens::FALSE,
    ?string $search = null,
    ?string $family = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`string(Environment3)`](../../doc/models/environment-3.md) | Query, Required | The network environment to query |
| `chainId` | `?string` | Query, Optional | Filter by chain ID (e.g., "1" for Ethereum, "56" for BSC, or a Solana pubkey) |
| `selector` | `?string` | Query, Optional | Filter by CCIP chain selector. Multiple selectors can be specified using comma-separated values |
| `internalId` | `?string` | Query, Optional | Filter by internal chain identifier. Multiple IDs can be specified using comma-separated values (e.g., "ethereum-mainnet,bsc-mainnet") |
| `outputKey` | [`?string(OutputKey)`](../../doc/models/output-key.md) | Query, Optional | Key to use for organizing the response data<br><br>**Default**: `OutputKey::CHAINID` |
| `enrichFeeTokens` | [`?string(EnrichFeeTokens)`](../../doc/models/enrich-fee-tokens.md) | Query, Optional | When set to 'true', returns detailed fee token information including addresses, names, and decimals instead of just symbol strings<br><br>**Default**: `EnrichFeeTokens::FALSE` |
| `search` | `?string` | Query, Optional | Unified search query. Automatically detects query type: selector (>17 digits), chainId (≤17 digits or Solana base58 hash), internalId (kebab-case), or displayName (fuzzy text search). Cannot be combined with chainId, selector, or internalId filters.<br><br>**Constraints**: *Maximum Length*: `100` |
| `family` | [`?string(Family)`](../../doc/models/family.md) | Query, Optional | Filter results by chain family. Only effective when using the search parameter. |

## Response Type

**200**: Successful response with chain data

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ChainApiResponse`](../../doc/models/chain-api-response.md).

## Example Usage

```php
$environment = Environment3::MAINNET;

$chainId = '1,56';

$selector = '5009297550715157269,13264668187771770619';

$internalId = 'ethereum-mainnet,bsc-mainnet';

$outputKey = OutputKey::CHAINID;

$enrichFeeTokens = EnrichFeeTokens::FALSE;

$search = 'ethereum';

$chainsApi = $client->getChainsApi();
$apiResponse = $chainsApi->getChains(
    $environment,
    $chainId,
    $selector,
    $internalId,
    $outputKey,
    $enrichFeeTokens,
    $search
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ChainApiResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "metadata": {
    "environment": "mainnet",
    "timestamp": "2024-03-14T12:00:00Z",
    "requestId": "123e4567-e89b-12d3-a456-426614174000",
    "ignoredChainCount": 0,
    "validChainCount": 2
  },
  "data": {
    "evm": {
      "1": {
        "chainId": 1,
        "displayName": "Ethereum",
        "selector": "5009297550715157269",
        "internalId": "ethereum-mainnet",
        "feeTokens": [
          "LINK",
          "WETH",
          "GHO"
        ],
        "router": "0x80226fc0Ee2b096224EeAc085Bb9a8cba1146f7D",
        "rmn": "0x411dE17f12D1A34ecC7F45f49844626267c75e81",
        "registryModule": "0x13022e3e6C77524308BD56AEd716E88311b2E533",
        "tokenAdminRegistry": "0xb22764f98dD05c789929716D677382Df22C05Cb6",
        "tokenPoolFactory": "0x17D8a409fE2ceF2d3808bcB61F14aBEFfc28876e",
        "chainType": "evm",
        "chainFamily": "evm",
        "supported": true
      }
    },
    "solana": {
      "solana-devnet": {
        "chainId": "solana-devnet",
        "displayName": "Solana Devnet",
        "selector": "16015286601757825753",
        "internalId": "solana-devnet",
        "feeTokens": [
          "LINK",
          "SOL"
        ],
        "router": "CCiPv7hcmEqNdMdJgmHDJmEJyCkBgLqxmcf87R1Gho6H",
        "rmn": "CRmNVnB7S6SqEPFG6m9dVp9fJJCjr3TC2TiAWB3RqNod",
        "feeQuoter": "FqbCVbS7a4ndxs9xZ8UmfL6LQsUhAJNkWxW3duJRrCWD",
        "chainType": "solana",
        "chainFamily": "solana",
        "supported": true
      }
    }
  },
  "ignored": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request parameters | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal server error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

