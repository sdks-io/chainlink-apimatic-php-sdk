
# Lane Details

*This model accepts additional fields of type array.*

## Structure

`LaneDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sourceChain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. | getSourceChain(): ChainInfo | setSourceChain(ChainInfo sourceChain): void |
| `destinationChain` | [`ChainInfo`](../../doc/models/chain-info.md) | Required | Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses. | getDestinationChain(): ChainInfo | setDestinationChain(ChainInfo destinationChain): void |
| `onRamp` | [`OnRamp`](../../doc/models/on-ramp.md) | Required | - | getOnRamp(): OnRamp | setOnRamp(OnRamp onRamp): void |
| `offRamp` | [`OffRamp`](../../doc/models/off-ramp.md) | Required | - | getOffRamp(): OffRamp | setOffRamp(OffRamp offRamp): void |
| `supportedTokens` | `string[]` | Required | List of supported token keys (e.g., LINK, CCIP-BnM, USDC) | getSupportedTokens(): array | setSupportedTokens(array supportedTokens): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\LaneDetailsBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainInfoBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\OnRampBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\OffRampBuilder;

$laneDetails = LaneDetailsBuilder::init(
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
        'supportedTokens7'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

