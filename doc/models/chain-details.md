
# Chain Details

*This model accepts additional fields of type array.*

## Structure

`ChainDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `chainId` | int\|string | Required | This is a container for one-of cases. | getChainId(): | setChainId( chainId): void |
| `displayName` | `string` | Required | Human-readable name of the chain. For supported chains, this comes from configuration. For unsupported chains, it is derived from the internalId. | getDisplayName(): string | setDisplayName(string displayName): void |
| `selector` | `string` | Required | CCIP chain selector | getSelector(): string | setSelector(string selector): void |
| `internalId` | `string` | Required | Internal identifier for the chain | getInternalId(): string | setInternalId(string internalId): void |
| `feeTokens` | string[]\|[FeeTokenEnriched](../../doc/models/fee-token-enriched.md)[] | Required | This is a container for one-of cases. | getFeeTokens(): array | setFeeTokens(array feeTokens): void |
| `router` | `string` | Required | CCIP Router contract address. Empty string for unsupported chains. | getRouter(): string | setRouter(string router): void |
| `rmn` | `string` | Required | Risk Management Network contract address. Empty string for unsupported chains. | getRmn(): string | setRmn(string rmn): void |
| `chainType` | [`string(ChainType)`](../../doc/models/chain-type.md) | Required | Type of blockchain | getChainType(): string | setChainType(string chainType): void |
| `chainFamily` | [`string(ChainFamily)`](../../doc/models/chain-family.md) | Required | Blockchain family grouping | getChainFamily(): string | setChainFamily(string chainFamily): void |
| `supported` | `bool` | Required | Whether this chain is fully supported with complete configuration. Unsupported chains have minimal details (empty router, rmn, feeTokens). | getSupported(): bool | setSupported(bool supported): void |
| `registryModule` | `?string` | Optional | Registry Module contract address (EVM chains only) | getRegistryModule(): ?string | setRegistryModule(?string registryModule): void |
| `tokenAdminRegistry` | `?string` | Optional | Token Admin Registry contract address (EVM and Aptos chains) | getTokenAdminRegistry(): ?string | setTokenAdminRegistry(?string tokenAdminRegistry): void |
| `tokenPoolFactory` | `?string` | Optional | Token Pool Factory contract address (EVM chains only) | getTokenPoolFactory(): ?string | setTokenPoolFactory(?string tokenPoolFactory): void |
| `feeQuoter` | `?string` | Optional | Fee Quoter address (Solana chains only) | getFeeQuoter(): ?string | setFeeQuoter(?string feeQuoter): void |
| `mcms` | `?string` | Optional | MCMS (Multi-Chain Management Service) address (Aptos chains only) | getMcms(): ?string | setMcms(?string mcms): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainDetailsBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\ChainType;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\ChainFamily;

$chainDetails = ChainDetailsBuilder::init(
    176,
    'displayName8',
    'selector6',
    'internalId8',
    [
        'String4'
    ],
    'router4',
    'rmn0',
    ChainType::TRON,
    ChainFamily::CANTON,
    false
)
    ->registryModule('registryModule2')
    ->tokenAdminRegistry('tokenAdminRegistry0')
    ->tokenPoolFactory('tokenPoolFactory8')
    ->feeQuoter('feeQuoter2')
    ->mcms('mcms8')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

