Below is a list of events that Omeka triggers during critical times of operation. Modules may attach to these events to extend Omeka's functionality. For example, in your module's `Module::attachListeners()`:

```php
$sharedEventManager->attach(
  'Omeka\Api\Adapter\ItemAdapter',
  'api.create.post',
  function (\Zend\EventManager\Event $event) {
    // do something
  }
);
```

# API Adapters

All classes that extend `Omeka\Api\Adapter\AbstractAdapter` trigger these events.

## api.execute.pre

* **services**: The service locator.
* **request**: The API request object.

Triggered before executing any API operation.

## api.execute.post

* **services**: The service locator.
* **request**: The API request object.
* **response**: The API response object.

Triggered after executing any API operation.

## api.*.pre

* **services**: The service locator.
* **request**: The API request object.

Triggered before executing a particular API operation. Replace the asterisk with one of the following operations: `search`, `create`, `batch_create`, `read`, `update`, or `delete`.

## api.*.post

* **services**: The service locator.
* **request**: The API request object.
* **response**: The API response object.

Triggered after executing a particular API operation. Replace the asterisk with one of the following operations: `search`, `create`, `batch_create`, `read`, `update`, or `delete`.

# API Entity Adapters

All classes that extend `Omeka\Api\Adapter\AbstractEntityAdapter` trigger these events.

## api.search.query

* services
* queryBuilder
* request

## api.find.query

* services
* queryBuilder
* request

## api.find.post

* services
* entity
* request

## api.validate.data.pre

* services
* entity
* request
* errorStore

## api.validate.entity.pre

* services
* entity
* request
* errorStore
