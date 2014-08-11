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
http:/example.com/api/items/100
```

## Resources

Resources are registered in configuration and implemented with adapter and representation classes. The adapter is responsible for performing [SCRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations on a resource. A representation is a read-only, serializable object that represents a resource.

## Operations

* search
* create
* batch_create
* read
* update
* delete