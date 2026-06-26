
# Fee Token Enriched

*This model accepts additional fields of type array.*

## Structure

`FeeTokenEnriched`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `symbol` | `string` | Required | Token symbol (e.g., LINK, WETH) | getSymbol(): string | setSymbol(string symbol): void |
| `name` | `string` | Required | Token name (e.g., Chainlink, Wrapped Ether) | getName(): string | setName(string name): void |
| `address` | `string` | Required | Token contract address on this chain | getAddress(): string | setAddress(string address): void |
| `decimals` | `int` | Required | Number of decimals for the token<br><br>**Constraints**: `>= 0`, `<= 18` | getDecimals(): int | setDecimals(int decimals): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\FeeTokenEnrichedBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$feeTokenEnriched = FeeTokenEnrichedBuilder::init(
    'symbol6',
    'name4',
    'address0',
    18
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

