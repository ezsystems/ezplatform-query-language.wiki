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

See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/matchall_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY MATCH ALL
```

### `MATCH NONE`

See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/matchnone_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY MATCH NONE
```

### `IS MAIN LOCATION`

See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/ismainlocation_criterion/

#### Usage example

```
SELECT LOCATION FILTER BY IS MAIN LOCATION
```

### `IS NOT MAIN LOCATION`

Negated `IS MAIN LOCATION` criterion

#### Usage example

```
SELECT LOCATION FILTER BY IS NOT MAIN LOCATION
```

### `IS VISIBLE`

Matches visible content/locations. See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/visibility_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY IS VISIBLE
```

### `IS HIDDEN`

Matches hidden content/locations. See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/visibility_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY IS HIDDEN
```

### `FIELD <field> IS EMPTY`

See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/isfieldempty_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY FIELD title IS EMPTY
```

### `FIELD <field> IS NOT EMPTY`

Negated `FIELD <field> IS EMPTY` criterion.


#### Usage example

```
SELECT CONTENT FILTER BY FIELD title IS NOT EMPTY
```

### `FIELD <field> <operator> <value>`

https://doc.ezplatform.com/en/master/guide/search/criteria_reference/field_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY FIELD author = :author
```

### `FIELD RELATION <field> <operator> <value>`

https://doc.ezplatform.com/en/master/guide/search/criteria_reference/fieldrelation_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY FIELD RELATION IN :ids
```

### `LOCATION PRIORITY <operator> <value>`

See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/priority_criterion/

#### Usage example

```
SELECT LOCATION FILTER BY LOCATION PRIORITY >= 1000
```

### `CREATED <operator> <value>`

Matches content based on one of the creation date. See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/datemetadata_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY CREATED < :timestamp
```

### `MODIFIED <operator> <value>`

Matches content based on one of the modification date. See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/datemetadata_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY MODIFIED >= :timestamp
```

See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/fulltext_criterion/

### `FULLTEXT <value> [FUZZINESS <value>] [BOOST <field>^<value> (, <field>^<value>)*]`

#### Usage example


```
SELECT CONTENT QUERY FULLTEXT "Lorem ipsum dolor" 
```

```
SELECT CONTENT QUERY FULLTEXT "Lorem ipsum dolor" FUZZINESS 0.5 BOOST title^2, short_title^1.5
```

### `OWNER <operator> <value>`

Matches content based on its owner. See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/usermetadata_criterion/

#### Usage example

```
SELECT CONTENT FILTER BY OWNER = :owner 
```

### `GROUP <operator> <value>`

Matches content based on group. See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/usermetadata_criterion/


#### Usage example

```
SELECT CONTENT FILTER BY GROUP = :group
```

### `MODIFIER <operator> <value>`

Matches content based on modifier. See https://doc.ezplatform.com/en/master/guide/search/criteria_reference/usermetadata_criterion/


#### Usage example

```
SELECT CONTENT FILTER BY MODIFIER = :modifier
```

### Sort expression


