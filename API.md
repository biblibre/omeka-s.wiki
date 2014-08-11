## Introduction

Omeka S executes most operations through API calls. Let's say you want to get item \#100 from the database:

```php
// Compose the request object.
$request = new Request(Request::READ, 'item');
$request->setId(100);
// Execute the request.
$response = $apiManager->execute($request);
// Get the representation.
$item = $response->getContent();

// The above could be written more concisely.
$item = $apiManager->read('item', 100)->getContent();

// Do something with the representation.
echo Zend\Json\Json::encode($item, true);
```

For HTTP clients we provide a RESTful interface on top of the API. An HTTP request for the above example looks something like this:

```
http://example.com/api/items/100
```

## API Resources

Resources are registered in configuration and implemented with adapter and representation classes. The adapter is responsible for performing [SCRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations on a resource. A representation is a read-only, serializable object that represents a resource.

## API Operations

### Search

Search for resources by criteria.

```php
$response = $apiManager->search('resources', array('foo' => 'bar'));
```

```
GET /api/resources?foo=bar
```

### Create

Create a resource.

```php
$response = $apiManager->create('resources', array('foo' => 'bar'));
```

```
POST /api/resources
Content-Type: application/json
{"foo":"bar"}
```

### Batch Create

Create resources in batch.

```php
$response = $apiManager->batchCreate('resources', array(
  array('foo' => 'bar'),
  array('baz' => 'bat'),
));
```

### Read

Get one resource.

```php
$response = $apiManager->read('resources', 100);
```

```
GET /api/resources/100
```

### Update

Update a resource.

```php
$response = $apiManager->update('resources', 100, array('foo' => 'bar'));
```

```
PUT /api/resources/100
Content-Type: application/json
{"foo":"bar"}
```

### Delete

Delete a resource.

```php
$response = $apiManager->delete('resources', 100);
```

```
DELETE /api/resources/100
```
