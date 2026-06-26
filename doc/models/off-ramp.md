
# Off Ramp

*This model accepts additional fields of type array.*

## Structure

`OffRamp`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `address` | `string` | Required | OffRamp contract address | getAddress(): string | setAddress(string address): void |
| `version` | `string` | Required | Normalized semantic version of the OffRamp contract<br><br>**Constraints**: *Pattern*: `^\d+\.\d+\.\d+$` | getVersion(): string | setVersion(string version): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\OffRampBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$offRamp = OffRampBuilder::init(
    'address2',
    'version2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

