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

### `IS NOT MAIN LOCATION`

### ``

### ``

### ``
### ``

| Criterion                                                                           | Example                                               |
|-------------------------------------------------------------------------------------|-------------------------------------------------------|
| `MATCH ALL`                                                                         |                   |
| `MATCH NONE`                                                                        | `SELECT CONTENT FILTER BY MATCH NONE`                 |
| `IS MAIN LOCATION`                                                                  | `SELECT LOCATION FILTER BY IS MAIN LOCATION`          |
| `IS NOT MAIN LOCATION`                                                              | `SELECT LOCATION FILTER BY IS NOT MAIN LOCATION`      |
| `FIELD <field> IS EMPTY`                                                            | `SELECT CONTENT FILTER BY FIELD title IS EMPTY`       |
| `FIELD <field> IS NOT EMPTY`                                                        | `SELECT CONTENT FILTER BY FIELD title IS NOT EMPTY`   |
| `FIELD <field> <operator> <value>`                                                  | `SELECT CONTENT FILTER BY FIELD author = :author`     |
| `FIELD RELATION <field> <operator> <value>`                                         | `SELECT CONTENT FILTER BY FIELD RELATION IN :ids`     |
| `LOCATION PRIORITY <operator> <value>`                                              | `SELECT LOCATION FILTER BY LOCATION PRIORITY >= 1000` |
| `CREATED <operator> <value>`                                                        | `SELECT CONTENT FILTER BY CREATED < :timestamp`       |
| `MODIFIED <operator> <value>`                                                       | `SELECT CONTENT FILTER BY MODIFIED >= :timestamp`     |
| `FULLTEXT <value> [FUZZINESS <value>] [BOOST <field>=<value> (, <field>=<value>)*]` | `SELECT CONTENT QUERY FULLTEXT "Lorem ipsum dolor"`   |

### Sort expression


