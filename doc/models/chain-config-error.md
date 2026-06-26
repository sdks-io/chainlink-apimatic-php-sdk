
# Chain Config Error

*This model accepts additional fields of type array.*

## Structure

`ChainConfigError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chainId` | `int` | Required | Chain ID of the failed configuration | getChainId(): int | setChainId(int chainId): void |
| `networkId` | `string` | Required | Network identifier of the failed configuration | getNetworkId(): string | setNetworkId(string networkId): void |
| `reason` | `string` | Required | Reason for the configuration failure | getReason(): string | setReason(string reason): void |
| `missingFields` | `string[]` | Required | List of missing required fields | getMissingFields(): array | setMissingFields(array missingFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainConfigErrorBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$chainConfigError = ChainConfigErrorBuilder::init(
    86,
    'networkId4',
    'reason4',
    [
        'missingFields1',
        'missingFields2'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

