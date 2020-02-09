`EZQL` service allows you to use EZQL statements in your PHP code.

```php
interface EZQL
{
    public function prepare(string $query): EZQLStatement;

    public function find(string $query, array $params = [], array $languageFilter = [], bool $filterOnUserPermissions = true): SearchResult;
}
```