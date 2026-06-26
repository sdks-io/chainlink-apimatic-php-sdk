
# Lane Api Response

*This model accepts additional fields of type array.*

## Structure

`LaneApiResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | [`LaneMetadata`](../../doc/models/lane-metadata.md) | Required | - | getMetadata(): LaneMetadata | setMetadata(LaneMetadata metadata): void |
| `data` | [`array<string,LaneDetails>`](../../doc/models/lane-details.md) | Required | Lane data organized by dynamic lane keys (e.g., '1_to_56', 'ethereum-mainnet_to_polygon-mainnet') | getData(): array | setData(array data): void |
| `ignored` | [`LaneConfigError[]`](../../doc/models/lane-config-error.md) | Required | List of lanes that could not be configured | getIgnored(): array | setIgnored(array ignored): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\LaneApiResponseBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\LaneMetadataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Environment;
use CcipDirectoryAndConfigurationRestApiV1Lib\Utils\DateTimeHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\LaneDetailsBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainInfoBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\OnRampBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\OffRampBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\LaneConfigErrorBuilder;

$laneApiResponse = LaneApiResponseBuilder::init(
    LaneMetadataBuilder::init(
        Environment::MAINNET,
        DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
        '000009f4-0000-0000-0000-000000000000',
        186,
        156
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    [
        'key0' => LaneDetailsBuilder::init(
            ChainInfoBuilder::init(
                214,
                'displayName6',
                'selector8',
                'internalId0'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            ChainInfoBuilder::init(
                250,
                'displayName6',
                'selector8',
                'internalId0'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OnRampBuilder::init(
                'address0',
                'version0'
            )
                ->enforceOutOfOrder(false)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OffRampBuilder::init(
                'address2',
                'version2'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            [
                'supportedTokens1',
                'supportedTokens0'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        'key1' => LaneDetailsBuilder::init(
            ChainInfoBuilder::init(
                214,
                'displayName6',
                'selector8',
                'internalId0'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            ChainInfoBuilder::init(
                250,
                'displayName6',
                'selector8',
                'internalId0'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OnRampBuilder::init(
                'address0',
                'version0'
            )
                ->enforceOutOfOrder(false)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OffRampBuilder::init(
                'address2',
                'version2'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            [
                'supportedTokens1',
                'supportedTokens0'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        'key2' => LaneDetailsBuilder::init(
            ChainInfoBuilder::init(
                214,
                'displayName6',
                'selector8',
                'internalId0'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            ChainInfoBuilder::init(
                250,
                'displayName6',
                'selector8',
                'internalId0'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OnRampBuilder::init(
                'address0',
                'version0'
            )
                ->enforceOutOfOrder(false)
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            OffRampBuilder::init(
                'address2',
                'version2'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            [
                'supportedTokens1',
                'supportedTokens0'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        LaneConfigErrorBuilder::init(
            'sourceChain4',
            'destinationChain4',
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

