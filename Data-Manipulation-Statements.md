## SELECT Statement

Select statement is used to retrieve repository objects: content, content info and locations.

```
SELECT <CONTENT|CONTENT INFO|LOCATION> 
    [FILTER BY criteria_expression] 
    [QUERY criteria_expression] 
    [ORDER BY sort_expression] 
    [LIMIT offset]
    [OFFSET limit]
```

### Criteria expression

### `MATCH ALL`

#### Usage example

```
SELECT CONTENT FILTER BY MATCH ALL
```

### `MATCH NONE`

#### Usage example

```
SELECT CONTENT FILTER BY MATCH NONE
```

### `IS MAIN LOCATION`

#### Usage example

```
SELECT LOCATION FILTER BY IS MAIN LOCATION
```

### `IS NOT MAIN LOCATION`

#### Usage example

```
SELECT LOCATION FILTER BY IS NOT MAIN LOCATION
```

### `FIELD <field> IS EMPTY`

#### Usage example

```
SELECT CONTENT FILTER BY FIELD title IS EMPTY
```

### `FIELD <field> IS NOT EMPTY`

#### Usage example

```
SELECT CONTENT FILTER BY FIELD title IS NOT EMPTY
```

### `FIELD <field> <operator> <value>`

#### Usage example

```
SELECT CONTENT FILTER BY FIELD author = :author
```

### `FIELD RELATION <field> <operator> <value>`

#### Usage example

```
SELECT CONTENT FILTER BY FIELD RELATION IN :ids
```

### `LOCATION PRIORITY <operator> <value>`

#### Usage example

```
SELECT LOCATION FILTER BY LOCATION PRIORITY >= 1000
```

### `CREATED <operator> <value>`

#### Usage example

```
SELECT CONTENT FILTER BY CREATED < :timestamp
```

### `MODIFIED <operator> <value>`

#### Usage example

```
SELECT CONTENT FILTER BY MODIFIED >= :timestamp
```

### `FULLTEXT <value> [FUZZINESS <value>] [BOOST <field>=<value> (, <field>=<value>)*]`

#### Usage example

```
SELECT CONTENT QUERY FULLTEXT "Lorem ipsum dolor"
```

### Sort expression


