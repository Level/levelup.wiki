# Modules

 - [plugins]()
 - [tools]()

## Plugins

### [level-cache](https://github.com/Raynos/level-cache)

A caching module you can place in front of a levelup database. It will cache a subset
of the database in an in-memory LRU cache based on configuration. It has an optional
synchronous API which will return from the cache only.

level-cache also doubles as in memory implementation of the levelup interface so that
it can be used in unit tests or other situations where you want mocks.

### [level-cbatch](https://github.com/kesla/level-cbatch)

Provides a chainable API for `db.batch` 

```js
db.cbatch()
    .put('foo', 'bar')
    .del('hello')
    .exec(callback)
```