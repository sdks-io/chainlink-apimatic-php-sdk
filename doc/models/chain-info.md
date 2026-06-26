
# Chain Info

Chain information used in lane endpoints. Note: chainType and chainFamily are intentionally excluded from this schema for API responses.

*This model accepts additional fields of type array.*

## Structure

`ChainInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chainId` | int\|string | Required | This is a container for one-of cases. | getChainId(): | setChainId( chainId): void |
| `displayName` | `string` | Required | Human-readable name of the chain | getDisplayName(): string | setDisplayName(string displayName): void |
| `selector` | `string` | Required | CCIP chain selector as a string | getSelector(): string | setSelector(string selector): void |
| `internalId` | `string` | Required | Internal identifier used in configuration | getInternalId(): string | setInternalId(string internalId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainInfoBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$chainInfo = ChainInfoBuilder::init(
    210,
    'displayName0',
    'selector4',
    'internalId6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

