
# Token Metadata

*This model accepts additional fields of type array.*

## Structure

`TokenMetadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `environment` | [`string(Environment)`](../../doc/models/environment.md) | Required | The network environment | getEnvironment(): string | setEnvironment(string environment): void |
| `timestamp` | `DateTime` | Required | ISO timestamp of the response | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `requestId` | `string` | Required | Unique identifier for the request | getRequestId(): string | setRequestId(string requestId): void |
| `ignoredTokenCount` | `int` | Required | Number of tokens ignored due to configuration issues<br><br>**Constraints**: `>= 0` | getIgnoredTokenCount(): int | setIgnoredTokenCount(int ignoredTokenCount): void |
| `validTokenCount` | `int` | Required | Number of valid tokens in the response<br><br>**Constraints**: `>= 0` | getValidTokenCount(): int | setValidTokenCount(int validTokenCount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenMetadataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Environment;
use CcipDirectoryAndConfigurationRestApiV1Lib\Utils\DateTimeHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$tokenMetadata = TokenMetadataBuilder::init(
    Environment::MAINNET,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    '000022de-0000-0000-0000-000000000000',
    130,
    202
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

