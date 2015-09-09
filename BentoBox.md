## General Methods

### getConfig([name])
Get an application configuration property

**parameters**
- `name` String - The name of the config property to return. If not specified, the entire config is returned

**returns**
- `Object` The config property


### use(extTemplate, [...])
Load an extension.
See [Extensions](Extensions) for more details.

**parameters**
- `extTemplate` Object - The extension template
- `...` * - Additional parameters to pass to the extension during initialization

**returns**
- `*` - The extension's public API


## Module Loading Methods

### load(dir, [collectionName], [as], [ignore])
Alias for `loadWithCollectionMap()`

### loadWithCollectionMap(dir, [collectionName], [as], [ignore])
Load modules from a directory. Optionally, attach a collection to each requested resource.
See [Module Loader](Module-Loader) for more information.

**parameters**
- `dir` String - The path to the directory
- `collectionName` String - The name of the collection to attach
- `as` String (`collectionName`) - Collection will be loaded into this variable name
- `ignore` RegExp - Pattern of files that should not be included

**returns**
- `EventEmitter`


### loadWithCollectionArray(dir, [collectionName], [as], [ignore])
The same as `loadWithCollectionMap` except collection data is attached as an array.
See [Module Loader](Module-Loader) for more information.

**parameters**
- `dir` String - The path to the directory
- `collectionName` String - The name of the collection to attach
- `as` String (`collectionName`) - Collection will be loaded into this variable name
- `ignore` RegExp - Pattern of files that should not be included

**returns**
- `EventEmitter`


## Collection Methods

### create(name)
Create a new collection

**parameters**
- `name` String - The name of the collection

**returns**
- `Collection` The new collection instance


### add(collection, ...)
Publish an item to the collection. If the collection does not exist, it will first be created.

**parameters**
- `collection` String - The name of the collection to publish to
- `...` * - Item data


### remove(collection, ...)
Remove an item from the collection. If the collection does not exist, it will first be created.

**parameters**
- `collection` String - The name of the collection to be removed from
- `...` * - Item data


### log(collection, message, level)

Publish a log message relating to the collection. Unlike using `add`, the collection does not store these items.

**parameters**
- `collection` String - The name of the collection to publish to
- `message` String - The log message
- `level` String ('info') - The log level. This is useful when using logging utilities such as Winston.


### on(collection)
Get the action methods for the collection. If the collection does not exist, it will be created.

**parameters**
- `collection` String - The name of the collection

**returns**
- `Object` - The action methods (e.g. add, remove, log)


### off(collection)
Get the action unsubscribe methods for the collection. Throws an error if the collection does not exist.

**parameters**
- `collection` String - The name of the collection

**returns**
- `Object` - The action methods (e.g. add, remove, log)