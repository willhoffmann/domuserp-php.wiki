### Topics:

* [List of products](#list-of-products)

### List of products

#### Description

**bold**: required

|PARAMETER|TYPE|DESCRIPTION|
|:----|:----|:----|
|pageSize|_integer_|Pagination of results.|
|start|_integer_|Start paging position.|

#### Example

```php
$productList = $domusClient->products()->getList();
```