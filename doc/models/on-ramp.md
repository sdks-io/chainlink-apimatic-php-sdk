
# On Ramp

*This model accepts additional fields of type array.*

## Structure

`OnRamp`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `address` | `string` | Required | OnRamp contract address | getAddress(): string | setAddress(string address): void |
| `version` | `string` | Required | Normalized semantic version of the OnRamp contract<br><br>**Constraints**: *Pattern*: `^\d+\.\d+\.\d+$` | getVersion(): string | setVersion(string version): void |
| `enforceOutOfOrder` | `?bool` | Optional | Whether the OnRamp enforces out-of-order execution | getEnforceOutOfOrder(): ?bool | setEnforceOutOfOrder(?bool enforceOutOfOrder): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\OnRampBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$onRamp = OnRampBuilder::init(
    'address0',
    'version0'
)
    ->enforceOutOfOrder(false)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

