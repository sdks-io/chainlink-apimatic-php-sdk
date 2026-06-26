
# Token Chain Info

*This model accepts additional fields of type array.*

## Structure

`TokenChainInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chainId` | int\|string | Required | This is a container for one-of cases. | getChainId(): | setChainId( chainId): void |
| `chainName` | `string` | Required | Human-readable name of the chain | getChainName(): string | setChainName(string chainName): void |
| `tokenAddress` | `string` | Required | Token contract address on this chain | getTokenAddress(): string | setTokenAddress(string tokenAddress): void |
| `decimals` | `int` | Required | Number of decimals used for the token<br><br>**Constraints**: `>= 0`, `<= 18` | getDecimals(): int | setDecimals(int decimals): void |
| `poolType` | [`string(PoolType)`](../../doc/models/pool-type.md) | Required | Type of pool for this token | getPoolType(): string | setPoolType(string poolType): void |
| `poolAddress` | `string` | Required | Token pool contract address (if applicable) | getPoolAddress(): string | setPoolAddress(string poolAddress): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\TokenChainInfoBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\PoolType;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$tokenChainInfo = TokenChainInfoBuilder::init(
    112,
    'chainName8',
    'tokenAddress2',
    18,
    PoolType::USDC,
    'poolAddress6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

