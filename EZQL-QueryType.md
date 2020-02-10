EZQL Statements could be used with [Query Controller](https://doc.ezplatform.com/en/latest/guide/controllers/#query-controller) or [Content query field type](https://doc.ezplatform.com/en/latest/guide/displaying_children_of_a_content_item/#using-the-content-query-field-type) thanks to build-in `EZQL` Query Type. 

## Parameters

`EZQL` Query Type accepts the following parameters:

| Name   | Required | Description                 |
|--------|----------|-----------------------------|
| `ezql` | yes      | `EZQL` statement to execute |
| `bind` | no       | Parameters values to bind   |

## Usage examples

### View configuration

```yaml
ezplatform:
    system: 
        site:
            content_view:
                full:
                    folder:
                        controller: ez_query:pagingQueryAction
                        template: full/folder.html.twig
                        match:
                            Identifier\ContentType: folder
                        params:
                            query:
                                query_type: EZQL
                                parameters:
                                    query: 'SELECT LOCATION FILTER BY ParentLocationId = :locationId AND ContentTypeIdentifier IN ("folder") ORDER BY ContentName DESC'
                                    bind:
                                        locationId: '@=location.id'
                                limit: 5
                                assign_results_to: items
```

### Content query field type

[[/images/cqft-config.png|Content query field type]]

