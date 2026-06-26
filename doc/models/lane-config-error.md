
# Lane Config Error

*This model accepts additional fields of type array.*

## Structure

`LaneConfigError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sourceChain` | `string` | Required | Source chain identifier that failed configuration | getSourceChain(): string | setSourceChain(string sourceChain): void |
| `destinationChain` | `string` | Required | Destination chain identifier that failed configuration | getDestinationChain(): string | setDestinationChain(string destinationChain): void |
| `reason` | `string` | Required | Human-readable reason for the configuration failure | getReason(): string | setReason(string reason): void |
| `missingFields` | `string[]` | Required | List of missing or invalid configuration fields | getMissingFields(): array | setMissingFields(array missingFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\LaneConfigErrorBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$laneConfigError = LaneConfigErrorBuilder::init(
    'sourceChain8',
    'destinationChain8',
    'reason2',
    [
        'missingFields3',
        'missingFields4',
        'missingFields5'
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

