## Keywords

EZQL use the following keywords (case insensitive):

```
ALL AND ASC BETWEEN BOOST BY CONTAINS CONTENT CREATED DESC EMPTY FALSE FULLTEXT FUZZINESS FIELD FILTER GROUP HIDDEN IN INFO IS LIKE LIMIT LOCATION MAIN MATCH MODIFIER MODIFIED NONE NOT OFFSET OR ORDER OWNER PRIORITY RELATION QUERY SELECT TRUE VISIBILE 
```

## Literal Values

### String 

A string is a sequence of characters enclosed within double quote characters. 

```
"Lorem ipsum dolor"
```

Within string the following escape sequences are supported: 

| Escape Sequence | Represented character          |
|-----------------|--------------------------------|
| `\\`            | A backslash character          |
| `\"`            | A double quote character       |
| `\n`            | A newline character            |
| `\r`            | A carriage return character    |
| `\t`            | A tab character                |

### Boolean 

Boolean values are specified using `FALSE` and `TRUE` keywords. For example: 

```
TRUE
FALSE
```

### Integer

Integer literal is specified using decimal format (base 10). 

```
1024
-256
```

### Float-point 

Floating point numbers are expressed as decimal fractions

```
2.5
0.5
.25
-7.5
``` 

### Range 

Values ranges are specified using the `a..b` syntax. For example:

```
1..10
```

In PHP equivalent of the above example is `[1, 10]`

### List 

Lists are represented using values separated with comma within parentheses. For example:

```
(1, 2, 3, 5, 7, 11, 13)
```

In PHP equivalent of the above example is `[1, 2, 3, 5, 7, 11, 13]`

## Parameters

Parameters are values, which will be bound during query execution. Parameter is specified using an identifier (lower/upper case letter or `_`  followed by any lower/upper case letter, digit or `_`) prefixed with colon character (`:`)

```
:parent_location_id
```
