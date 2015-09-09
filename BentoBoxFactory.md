## BentoBoxFactory

### getInstance([config], [cb])

**parameters**
- `config` [Object|String] The object to override the loaded config, or if String, the directory to load configuration

- `cb` [Function] Could be used instead of the returned event emitter

**returns**
- `EventEmitter`

### Events

#### ready
when application configuration has loaded.

**returns**
- `BentoBox` The Bento Box instance