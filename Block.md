Block object represents **placed** block

## Fields

| Field name | Field description                    |
|------------|--------------------------------------|
| Location   | Block location                       |
| Material   | Block material                       |
| BlockData  | Block data. Depends on the material. |

## JSON example
```json
{
  "location": {
    "world": "the_nether",
    "x": 0,
    "y": 10,
    "z": 0
  },
  "material": "NETHERRACK"
}
```