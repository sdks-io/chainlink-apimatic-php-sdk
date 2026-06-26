
# Chain Details Fee Tokens

## Data Type

`string[]|FeeTokenEnriched[]`

## Cases

| Type |
|  --- |
| `string[]` |
| [`FeeTokenEnriched[]`](../../../doc/models/fee-token-enriched.md) |

## string[]

### Initialization Code

#### Example

```php
$value = [
    'String1'
];
```

## FeeTokenEnriched[]

### Initialization Code

#### Example

```php
$value = [
    FeeTokenEnrichedBuilder::init(
        'symbol6',
        'name2',
        'address8',
        18
    )->build()
];
```

