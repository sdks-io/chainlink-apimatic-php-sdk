# Tokens

Token information endpoints

```php
$tokensApi = $client->getTokensApi();
```

## Class Name

`TokensApi`


# Get Tokens

Returns information about Cross-Chain Interoperability Protocol (CCIP) supported tokens. The response includes token details organized by token symbol, with chain-specific information nested under each token and indexed by chain ID or selector (depending on the outputKey parameter).

```php
function getTokens(
    string $environment,
    ?string $tokenId = null,
    ?string $chainId = null,
    ?string $outputKey = OutputKey::CHAINID
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `environment` | [`string(Environment3)`](../../doc/models/environment-3.md) | Query, Required | The network environment to query |
| `tokenId` | `?string` | Query, Optional | Filter by token canonical identifier (e.g., "LINK" for Chainlink token, or "LINK,ETH" for multiple tokens) |
| `chainId` | `?string` | Query, Optional | Filter by chain ID where the token is supported (e.g., "1" for Ethereum, or "1,56" for Ethereum and BSC) |
| `outputKey` | [`?string(OutputKey)`](../../doc/models/output-key.md) | Query, Optional | Key to use for organizing the response data<br><br>**Default**: `OutputKey::CHAINID` |

## Response Type

**200**: Successful response with token data

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TokenApiResponse`](../../doc/models/token-api-response.md).

## Example Usage

```php
$environment = Environment3::MAINNET;

$tokenId = 'LINK,ETH';

$chainId = '1,56';

$outputKey = OutputKey::CHAINID;

$tokensApi = $client->getTokensApi();
$apiResponse = $tokensApi->getTokens(
    $environment,
    $tokenId,
    $chainId,
    $outputKey
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TokenApiResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request parameters | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 500 | Internal server error | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

