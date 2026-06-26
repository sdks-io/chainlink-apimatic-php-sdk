
# Error Response Exception

*This model accepts additional fields of type array.*

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `error` | `string` | Required | Error type identifier | getError(): string | setError(string error): void |
| `message` | `string` | Required | Human-readable error message | getMessage(): string | setMessage(string message): void |
| `requestId` | `?string` | Optional | Unique identifier for the request, useful for debugging and support | getRequestId(): ?string | setRequestId(?string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

