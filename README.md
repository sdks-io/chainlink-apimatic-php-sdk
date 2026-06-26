
# Getting Started with CCIP directory and configuration REST API (v1)

## Introduction

**Deprecation:** This CCIP Directory and configuration REST API (v1), including `/api/ccip/v1/*` on docs.chain.link, is **planned for deprecation soon**. Timelines and migration guidance will be published in the [CCIP Tools documentation](https://docs.chain.link/ccip/tools/). For new integrations, prefer the [CCIP Tools REST API (v2)](https://docs.chain.link/ccip/tools/api/) where it meets your needs.

REST API for CCIP supported chains, tokens, lanes, and related configuration on docs.chain.link. This is distinct from the CCIP Tools REST API (v2), which covers messages, lane latency, intents, and related tooling (https://docs.chain.link/ccip/tools/api/). For on-chain Solidity, Move, SVM, and TON interfaces, see https://docs.chain.link/ccip/api-reference.

To get started quickly, you can download our [Postman Collection](/api/ccip/v1/postman-collection.json) which includes all endpoints and example requests.

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "chainlink/chainlink-apimatic-sdk:0.0.2"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "chainlink/chainlink-apimatic-sdk": "0.0.2"
}
```

You can also view the package at:
https://packagist.org/packages/chainlink/chainlink-apimatic-sdk#0.0.2

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |

The API client can be initialized as follows:

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Logging\LoggingConfigurationBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Logging\RequestLoggingConfigurationBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use CcipDirectoryAndConfigurationRestApiV1Lib\Environment;
use CcipDirectoryAndConfigurationRestApiV1Lib\CcipDirectoryAndConfigurationRestApiV1ClientBuilder;

$client = CcipDirectoryAndConfigurationRestApiV1ClientBuilder::init()
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Production server |
| ENVIRONMENT2 | Development server |

## List of APIs

* [Chains](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/controllers/chains.md)
* [Tokens](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/controllers/tokens.md)
* [Lanes](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/controllers/lanes.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/chainlink-apimatic-php-sdk/tree/0.0.2/doc/api-response.md)

