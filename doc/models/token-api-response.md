
# Token Api Response

*This model accepts additional fields of type array.*

## Structure

`TokenApiResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | [`TokenMetadata`](../../doc/models/token-metadata.md) | Required | - | getMetadata(): TokenMetadata | setMetadata(TokenMetadata metadata): void |
| `data` | [`array<string,TokenChainData>`](../../doc/models/token-chain-data.md) | Required | Token data indexed by token symbol and then by chain ID/selector | getData(): array | setData(array data): void |
| `ignored` | [`TokenConfigError[]`](../../doc/models/token-config-error.md) | Required | List of tokens that were ignored due to configuration issues | getIgnored(): array | setIgnored(array ignored): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenApiResponseBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenMetadataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Environment;
use CcipDirectoryAndConfigurationRestApiV1Lib\Utils\DateTimeHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenChainDataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\PoolType;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenConfigErrorBuilder;

$tokenApiResponse = TokenApiResponseBuilder::init(
    TokenMetadataBuilder::init(
        Environment::MAINNET,
        DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
        '000009f4-0000-0000-0000-000000000000',
        212,
        32
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    [
        'key0' => TokenChainDataBuilder::init(
            242,
            'chainName4',
            'tokenAddress4',
            16,
            PoolType::LOCKRELEASE,
            'poolAddress2'
        )
            ->name('name0')
            ->symbol('symbol2')
            ->destinations(
                [
                    'destinations8'
                ]
            )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        'key1' => TokenChainDataBuilder::init(
            242,
            'chainName4',
            'tokenAddress4',
            16,
            PoolType::LOCKRELEASE,
            'poolAddress2'
        )
            ->name('name0')
            ->symbol('symbol2')
            ->destinations(
                [
                    'destinations8'
                ]
            )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        TokenConfigErrorBuilder::init(
            'symbol0',
            'reason6',
            [
                'missingFields9',
                'missingFields0'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

