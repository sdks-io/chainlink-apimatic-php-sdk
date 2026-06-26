
# Data

Chain details grouped by chain family

*This model accepts additional fields of type array.*

## Structure

`Data`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `evm` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | EVM chain details keyed by the specified output key | getEvm(): ?array | setEvm(?array evm): void |
| `solana` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | Solana chain details keyed by the specified output key | getSolana(): ?array | setSolana(?array solana): void |
| `aptos` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | Aptos chain details keyed by the specified output key | getAptos(): ?array | setAptos(?array aptos): void |
| `sui` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | Sui chain details keyed by the specified output key | getSui(): ?array | setSui(?array sui): void |
| `tron` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | Tron chain details keyed by the specified output key | getTron(): ?array | setTron(?array tron): void |
| `canton` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | Canton chain details keyed by the specified output key | getCanton(): ?array | setCanton(?array canton): void |
| `ton` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | TON chain details keyed by the specified output key | getTon(): ?array | setTon(?array ton): void |
| `stellar` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | Stellar chain details keyed by the specified output key | getStellar(): ?array | setStellar(?array stellar): void |
| `starknet` | [`?array<string,ChainDetails>`](../../doc/models/chain-details.md) | Optional | Starknet chain details keyed by the specified output key | getStarknet(): ?array | setStarknet(?array starknet): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\DataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainDetailsBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\ChainType;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\ChainFamily;

$data = DataBuilder::init()
    ->evm(
        [
            'key0' => ChainDetailsBuilder::init(
                136,
                'displayName2',
                'selector6',
                'internalId8',
                [
                    'String4',
                    'String5'
                ],
                'router4',
                'rmn0',
                ChainType::SUI,
                ChainFamily::CANTON,
                false
            )
                ->registryModule('registryModule8')
                ->tokenAdminRegistry('tokenAdminRegistry0')
                ->tokenPoolFactory('tokenPoolFactory8')
                ->feeQuoter('feeQuoter2')
                ->mcms('mcms8')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->solana(
        [
            'key0' => ChainDetailsBuilder::init(
                10,
                'displayName8',
                'selector6',
                'internalId8',
                [
                    'String4',
                    'String5'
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
                ->build(),
            'key1' => ChainDetailsBuilder::init(
                10,
                'displayName8',
                'selector6',
                'internalId8',
                [
                    'String4',
                    'String5'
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
                ->build(),
            'key2' => ChainDetailsBuilder::init(
                10,
                'displayName8',
                'selector6',
                'internalId8',
                [
                    'String4',
                    'String5'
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
                ->build()
        ]
    )
    ->aptos(
        [
            'key0' => ChainDetailsBuilder::init(
                64,
                'displayName6',
                'selector8',
                'internalId0',
                [
                    'String2',
                    'String3',
                    'String4'
                ],
                'router6',
                'rmn8',
                ChainType::SOLANA,
                ChainFamily::SOLANA,
                false
            )
                ->registryModule('registryModule0')
                ->tokenAdminRegistry('tokenAdminRegistry2')
                ->tokenPoolFactory('tokenPoolFactory0')
                ->feeQuoter('feeQuoter4')
                ->mcms('mcms0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            'key1' => ChainDetailsBuilder::init(
                64,
                'displayName6',
                'selector8',
                'internalId0',
                [
                    'String2',
                    'String3',
                    'String4'
                ],
                'router6',
                'rmn8',
                ChainType::SOLANA,
                ChainFamily::SOLANA,
                false
            )
                ->registryModule('registryModule0')
                ->tokenAdminRegistry('tokenAdminRegistry2')
                ->tokenPoolFactory('tokenPoolFactory0')
                ->feeQuoter('feeQuoter4')
                ->mcms('mcms0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->sui(
        [
            'key0' => ChainDetailsBuilder::init(
                216,
                'displayName4',
                'selector0',
                'internalId2',
                [
                    'String0',
                    'String1'
                ],
                'router8',
                'rmn6',
                ChainType::TRON,
                ChainFamily::CANTON,
                false
            )
                ->registryModule('registryModule8')
                ->tokenAdminRegistry('tokenAdminRegistry4')
                ->tokenPoolFactory('tokenPoolFactory2')
                ->feeQuoter('feeQuoter6')
                ->mcms('mcms2')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->tron(
        [
            'key0' => ChainDetailsBuilder::init(
                140,
                'displayName2',
                'selector2',
                'internalId4',
                [
                    'String8',
                    'String9'
                ],
                'router0',
                'rmn6',
                ChainType::TRON,
                ChainFamily::STARKNET,
                false
            )
                ->registryModule('registryModule6')
                ->tokenAdminRegistry('tokenAdminRegistry6')
                ->tokenPoolFactory('tokenPoolFactory4')
                ->feeQuoter('feeQuoter8')
                ->mcms('mcms4')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

