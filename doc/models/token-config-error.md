
# Token Config Error

*This model accepts additional fields of type array.*

## Structure

`TokenConfigError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `string` | Required | Token symbol | getSymbol(): string | setSymbol(string symbol): void |
| `reason` | `string` | Required | Reason for the configuration error | getReason(): string | setReason(string reason): void |
| `missingFields` | `string[]` | Required | List of missing required fields | getMissingFields(): array | setMissingFields(array missingFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenConfigErrorBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$tokenConfigError = TokenConfigErrorBuilder::init(
    'symbol0',
    'reason6',
    [
        'missingFields9',
        'missingFields0'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

