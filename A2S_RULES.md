# Synopsis

Structure reflecting the response of an [A2S\_RULES](https://developer.valvesoftware.com/wiki/Server_queries#A2S_RULES) query.

# Example

```c
#include <ssq/a2s.h>

#include <stdio.h>

SSQ_SERVER server;

// ...

uint16_t rule_count = 0;
A2S_RULES *rules = ssq_rules(&server, &rule_count);
if (ssq_server_ok(&server)) {
    for (uint16_t i = 0; i < rule_count; ++i)
        printf("%s = %s\n", rules[i].name, rules[i].value);
    ssq_rules_free(rules, rule_count);
} else {
    // ...
}

// ...
```

# Fields

|Identifier|Type    |Description                 |
|----------|--------|----------------------------|
|name      |`char *`|Name of the rule.           |
|name\_len |`size_t`|Length of the `name` string.|
|value     |`char *`|Value of the rule.          |
|value\_len|`size_t`|Length of the `value` field.|

# Functions

## ssq\_rules

Send an A2S\_RULES query to a Source game server.

### Arguments

|Name       |Type          |Nullable|Description                     |
|-----------|--------------|--------|--------------------------------|
|server     |`SSQ_SERVER *`|no      |Source game server to query.    |
|rule\_count|`uint16_t *`  |no      |Number of rules in the response.|

### Return value

Returns `NULL` when an error occurs, otherwise returns an `A2S_RULES` structure
array of size `*rule_count` containing the rules the server is using.

### Notes

⚠️ The A2S\_RULES structure array must be freed with [`ssq_rules_free`](https://github.com/BinaryAlien/libssq/wiki/A2S_RULES#ssq_rules_free) when done using it.

⚠️ When an error occurs, it must be cleared with [`ssq_server_err_clr`](https://github.com/BinaryAlien/libssq/wiki/SSQ_SERVER#ssq_server_err_clr) when done handling it.

## ssq\_rules\_free

Free an A2S\_RULES structure array.

### Arguments

|Name       |Type          |Nullable|Description                        |
|-----------|--------------|--------|-----------------------------------|
|rules      |`A2S_RULES  *`|no      |A2S\_RULES structure array to free.|
|rule\_count|`uint16_t`    |        |Number of rules in the array.      |
