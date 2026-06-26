
# Token Details

*This model accepts additional fields of type array.*

## Structure

`TokenDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `string` | Required | Token symbol identifier | getSymbol(): string | setSymbol(string symbol): void |
| `lanes` | `array` | Required | Available token lanes: source chain to array of destination chains | getLanes(): array | setLanes(array lanes): void |
| `chains` | [`TokenChainInfo[]`](../../doc/models/token-chain-info.md) | Required | Detailed information about the token on each chain | getChains(): array | setChains(array chains): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenDetailsBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenChainInfoBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\PoolType;

$tokenDetails = TokenDetailsBuilder::init(
    'symbol6',
    [
        'key0' => ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
        'key1' => ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
    ],
    [
        TokenChainInfoBuilder::init(
            246,
            'chainName0',
            'tokenAddress0',
            18,
            PoolType::LOCKRELEASE,
            'poolAddress8'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

