
# Chain Api Response

*This model accepts additional fields of type array.*

## Structure

`ChainApiResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `metadata` | [`ChainMetadata`](../../doc/models/chain-metadata.md) | Required | - | getMetadata(): ChainMetadata | setMetadata(ChainMetadata metadata): void |
| `data` | [`Data`](../../doc/models/data.md) | Required | Chain details grouped by chain family | getData(): Data | setData(Data data): void |
| `ignored` | [`ChainConfigError[]`](../../doc/models/chain-config-error.md) | Required | List of chains that could not be configured | getIgnored(): array | setIgnored(array ignored): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainApiResponseBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainMetadataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Environment;
use CcipDirectoryAndConfigurationRestApiV1Lib\Utils\DateTimeHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\SearchType;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\DataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainDetailsBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\ChainType;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\ChainFamily;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainConfigErrorBuilder;

$chainApiResponse = ChainApiResponseBuilder::init(
    ChainMetadataBuilder::init(
        Environment::MAINNET,
        DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
        '000009f4-0000-0000-0000-000000000000',
        134,
        148
    )
        ->searchQuery('searchQuery4')
        ->searchType(SearchType::SELECTOR)
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    DataBuilder::init()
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
        ->build(),
    [
        ChainConfigErrorBuilder::init(
            192,
            'networkId6',
            'reason6',
            [
                'missingFields9',
                'missingFields0'
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

