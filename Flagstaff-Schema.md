## Flagstaff Schema (Version 1)

The flagstaff schema defines four fields:

|     Key    |    Type    | Required |                   Description                  |
|:----------:|:----------:|:--------:|:----------------------------------------------:|
| key        |   string   | required | unique identifier for the key                  |
| enabled    |    bool    | required | whether or not the feature should be enabled   |
| parameters | dictionary | optional | parameters associated with the flag            |
| ttl        |   double   | optional | time until the flag should expire (in seconds) |

_Example JSON:_
```JSON
{
    "key": "flag_name",
    "enabled": true,
    "parameters": {
        "some_param": 10,
    },
    "ttl": 30.0,
}
```
