
# Token Chain Data

*This model accepts additional fields of type array.*

## Structure

`TokenChainData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chainId` | int\|string | Required | This is a container for one-of cases. | getChainId(): | setChainId( chainId): void |
| `chainName` | `string` | Required | Human-readable name of the chain | getChainName(): string | setChainName(string chainName): void |
| `tokenAddress` | `string` | Required | Token contract address on this chain | getTokenAddress(): string | setTokenAddress(string tokenAddress): void |
| `decimals` | `int` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` | getDecimals(): int | setDecimals(int decimals): void |
| `poolType` | [`string(PoolType)`](../../doc/models/pool-type.md) | Required | Type of pool for this token | getPoolType(): string | setPoolType(string poolType): void |
| `poolAddress` | `string` | Required | Token pool contract address (if applicable) | getPoolAddress(): string | setPoolAddress(string poolAddress): void |
| `name` | `?string` | Optional | Name of the token | getName(): ?string | setName(?string name): void |
| `symbol` | `?string` | Optional | Symbol of the token | getSymbol(): ?string | setSymbol(?string symbol): void |
| `destinations` | `?(string[])` | Optional | Destination chains this token can be sent to | getDestinations(): ?array | setDestinations(?array destinations): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenChainDataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\PoolType;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$tokenChainData = TokenChainDataBuilder::init(
    156,
    'chainName6',
    'tokenAddress4',
    18,
    PoolType::USDC,
    'poolAddress4'
)
    ->name('name2')
    ->symbol('symbol6')
    ->destinations(
        [
            'destinations4'
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

