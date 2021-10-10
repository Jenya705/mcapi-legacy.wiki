Error object represents server exception.

## Fields

| Field name | Field description               |
|------------|---------------------------------|
| code       | Code                            |
| namespace  | Namespace (for mcapi - "mcapi") |
| reason     | Reason                          |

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