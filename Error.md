Error object represents server exception.

## Fields

| Field name | Field description                     |
|------------|---------------------------------------|
| code       | Error code                            |
| namespace  | Error namespace (for mcapi - "mcapi") |
| reason     | Error reason                          |

## Concepts

### Namespace
Error namespace created because codes in addons can repeat.

## JSON Example
**PlayerNotFound error**
```json
{
  "code": 1,
  "namespace": "mcapi",
  "reason": "Player jenya705 is not found"
}
```