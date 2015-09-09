## Overview

Collections are at the heart of Bento Box. They can be thought of as data pipelines between components. Collections adhere to a publish/subscribe paradigm. In addition to pushing new data to subscribers, collections also store data. This allows all data to be pushed to "late subscribers." A late subscriber is any subscriber that is initialized after data has published to the collection. Collections offer two action methods for augmenting the data: `add` and `remove`. Publishers use these methods to make changes the internal collection storage. Subscribers use these methods to be informed of changes to the collection data. A third action method exists, `log`. Unlike the other two, however, it does not alter the data in the collection; Nor do its values get stored. `log` is useful for debugging and application logging purposes. The data stored by a collection can be represented in one of two ways (or both at the same time!): as an array of values, or as a key/value map.

## Pushing to a Collection

```javascript
bentoBox.add('controllers', 'controller1')
bentoBox.remove('controllers', 'controller2')
```

## Subscribing to a Collection

When subscribing to the action methods of a collection, use the second parameter to filter the data. Since the data being pushed to the collection could be coming from anywhere, it is a good idea to validate that data before acting on it.

```javascript
bentoBox.on('controllers').add(
    function(data) {
        // Do something with the new controller
    },
    function(data) {
        // Filter the data
        return true
    }
)

bentoBox.on('controllers').remove(
    function(data) {
        // Remove the controller
    },
    function(data) {
        // Filter the data
        return true
    }
)
```

## Differences Between Array and Key/Value Storage

When publishing an item to a collection that is meant to be stored as an element in a array, only two arguments need to be passed to the `add` method: The name of the collection, and the value to be stored. However, when publishing an item for key/value storage, the arguments are needed: The name of the collection, the key, and the value.

```javascript
// Array storage
bentoBox.add('collection', 'value')

// Key/value storage
bentoBox.add('collection', 'key', 'value')
```

Similarly, when subscribing to a collection with array storage, the callback methods will only receive one argument: the value of the item. When subscribing to a collection with key/value storage, the callback methods will receive two arguments: the key, and the value.

```javascript
// Array storage
bentoBox.on('collection').remove(
    function(value) {
        // Remove the controller
    }
)

// Key/value storage
bentoBox.on('collection').remove(
    function(key, value) {
        // Remove the controller
    }
)
```
