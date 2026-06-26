
# Chain Metadata

*This model accepts additional fields of type array.*

## Structure

`ChainMetadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `environment` | [`string(Environment)`](../../doc/models/environment.md) | Required | The network environment | getEnvironment(): string | setEnvironment(string environment): void |
| `timestamp` | `DateTime` | Required | ISO timestamp of the response | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `requestId` | `string` | Required | Unique identifier for the request | getRequestId(): string | setRequestId(string requestId): void |
| `ignoredChainCount` | `int` | Required | Number of chains ignored due to configuration issues<br><br>**Constraints**: `>= 0` | getIgnoredChainCount(): int | setIgnoredChainCount(int ignoredChainCount): void |
| `validChainCount` | `int` | Required | Number of valid chains in the response<br><br>**Constraints**: `>= 0` | getValidChainCount(): int | setValidChainCount(int validChainCount): void |
| `searchQuery` | `?string` | Optional | The search query that was used (only present when search parameter was provided) | getSearchQuery(): ?string | setSearchQuery(?string searchQuery): void |
| `searchType` | [`?string(SearchType)`](../../doc/models/search-type.md) | Optional | The detected type of search query. 'selector' for CCIP selectors (>17 digits), 'chainId' for chain IDs (≤17 digits or Solana base58), 'internalId' for kebab-case identifiers, 'displayName' for fuzzy text search. | getSearchType(): ?string | setSearchType(?string searchType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Builders\ChainMetadataBuilder;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\Environment;
use CcipDirectoryAndConfigurationRestApiV1Lib\Utils\DateTimeHelper;
use CcipDirectoryAndConfigurationRestApiV1Lib\Models\SearchType;
use CcipDirectoryAndConfigurationRestApiV1Lib\ApiHelper;

$chainMetadata = ChainMetadataBuilder::init(
    Environment::MAINNET,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    '0000086e-0000-0000-0000-000000000000',
    0,
    14
)
    ->searchQuery('searchQuery4')
    ->searchType(SearchType::INTERNALID)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

