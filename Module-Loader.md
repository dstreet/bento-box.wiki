## Overview

Bento Box extends Node's ability to load modules by allowing the application developer to load entire directories. This is useful for loading configuration files, or for instance, application controllers. Bento Box also allows modules to be loaded with a particular context, such as a Bento Box collection. See [BentoBox](BentoBox) for appropriate API methods. The module loader recursively and asynchronously loads modules from a directory.

## Asynchronous Module Loading

Modules loaded by the module loader are loaded asynchronously. Each top-level object in the directory is emitted through an event emitter. Additionally, once all modules have been loaded a final event will be emitted with all of the modules.

```javascript
var loader = bentoBox.load('/module/path')

loader.on('error', function(err, modulePath) {
    // Failed to load a module
})

loader.on('data', function(moduleName, moduleData) {
    // Do something with each loaded module
})

loader.on('end', function(allModules) {
    // Do something when all modules have been loaded
})
```

## Directory -> Object Relationship

When loading a directory, file names are converted to object keys, and the modules exported from the file are the property's value. For example, a call the the module loader with the following `config` directory would return:

```
── config
   ├─ index.js
   ├─ server
   │  ├─ routes.js
   │  └─ settings.js
   ├─ database.js
   └─ production.js
```
```javascript
{
    database: // exports from database.js,
    production: // exports from production.js,
    server: {
      routes:   // exports from server/routes.js,
      settings: // exports from server/settings.js
    }
}
```

## Extending Defaults

When an `index.js` file is present in a directory, it serves as the base for all other exports in that directory. For example, see how the exports from `database.js` override those from `index.js`.

```javascript
// index.js
module.exports = {
    database: {
        host: 'http://localhost'
    }
}

// database.js
module.exports = {
    host: 'http://127.0.0.1'
}

// results
{
    database: {
        host: 'http://127.0.0.1'
    }
    ...
}
```

## Environment-Specific Modules

Additionally, the configuration loader is environment aware, and any top-level exports matching the current `NODE_ENV` will override all others. Using the above example, if the `NODE_ENV` is set to 'production':

```javascript
// production.js
module.exports = {
    database: {
        host: 'http://68.102.3.1'
    }
}

// result
{
    database: {
        host: 'http://68.102.3.1'
    }
    ...
}
```