`EzSystems\EzPlatformQueryLanguage\API\Repository\EZQL` service allows you to execute EZQL statements in your PHP code using API simlar to e.g. `PDO`:

```php
namespace EzSystems\EzPlatformQueryLanguage\API\Repository;

use eZ\Publish\API\Repository\Values\Content\Search\SearchResult;
use EzSystems\EzPlatformQueryLanguage\API\Repository\EZQL\EZQLStatement;

interface EZQL
{
    /**
     * Prepare an EZQL statement for execution.
     */
    public function prepare(string $query): EZQLStatement;

    /**
     * Prepare and execute an EZQL statement.
     *
     * Shortcut for:
     *
     *     $stmt = $ezql->prepare($query);
     *     $stmt->setParams($params);
     *     $stmt->setLanguageFilter($languageFilter);
     *     $stmt->setFilterOnPermissions($filterOnUserPermissions);
     *
     *     $results = $stmt->execute();
     */
    public function find(
        string $query,
        array $params = [],
        array $languageFilter = [],
        bool $filterOnUserPermissions = true
    ): SearchResult;
}
```

## Usage examples

### Using `prepare` method

```php
$query = <<<EZQL
    SELECT CONTENT INFO
        FILTER BY ContentTypeIdentifier IN :identifiers
        ORDER BY ContentName ASC 
        LIMIT :limit 
        OFFSET :offset
EZQL;

// 1. Prepare EZQL statatment 
$stmt = $this->ezql->prepare($query);
// 2. Bind parameters
$stmt->bindParam('identifiers', ['user_group']);
$stmt->bindParam('limit', 25);
$stmt->bindParam('offset', 0);

// 3. Execute and iterate over query results
foreach ($stmt->execute() as $result) {
    /** @var \eZ\Publish\API\Repository\Values\Content\ContentInfo $contentInfo */
    $contentInfo = $result->valueObject;

    # ...
}      
```

### Using `find` method

`EzSystems\EzPlatformQueryLanguage\API\Repository\EZQL::find` method allows you to prepare statment, bind parameters and execute statment in one call. 

```php
$query = "SELECT CONTENT INFO FILTER BY ContentTypeIdentifier IN :identifiers 
    ORDER BY ContentName ASC LIMIT :limit OFFSET :offset"

// 1. Prepare and execute an EZQL statement
$results = $this->ezql->find($query, [
    'identifiers' => ['user_group'],
    'limit' => 25,
    'offset' => 0,
]);

// 2. Iterate over query results
foreach ($results as $result) {
    /** @var \eZ\Publish\API\Repository\Values\Content\ContentInfo $contentInfo */
    $contentInfo = $result->valueObject;

    # ...
}
```
