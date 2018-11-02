# Modules

> 🐔 **Note.** We are in the process of moving this list of modules to [Level/awesome](https://github.com/Level/awesome). If you'd like to add yours, please consider making a PR to `Level/awesome` (see [Contributing](https://github.com/Level/awesome#contributing)) instead of editing this wiki. We welcome all contributions. Thanks for sharing your work! ❤️ 

---

 - **[Complete databases](#databases)** - Node.js databases built with LevelUP / LevelDB
 - **[ORMs](#orms)** - Object Relational Models that make 
 - **[Storage back-ends](#storage)** - Alternative storage back-ends for LevelUP
 - **[Plugins](#plugins)** - extending LevelUP
   - ***[Replication](#replication)***
 - **[Modules](#modules-1)** - using LevelUP or providing external utilities for LevelUP
 - **[write-streams](#write-streams)** - write stream implementations for writing data to LevelUP
 - **[Tools](#tools)** - LevelUP / LevelDB related tools and utilities











<a name="databases"></a>
## Complete databases

### [couchup](https://github.com/mikeal/couchup)

A CouchDB implementation on top of LevelUP.

### [dat](https://github.com/maxogden/dat)

Dat is a built on top of LevelDB and lets you build streaming data pipelines that can be shared and replicated by others.

### [firedup](https://github.com/eugeneware/firedup)

A node.js implementation of firebase based on leveldb/levelup

### [len](https://github.com/binocarlos/len)

Len is a resource booking database using LevelDB for storage.  Useful for calendar and gantt chart apps and for questions like 'can a customer book this resource starting X and ending Y'.

### [lem](https://github.com/binocarlos/lem)

Lem is a telemetry storage database using LevelDB.  Keys are indexed by timestamp and you can read values in-between 2 points in time.

### [LevelGraph](https://github.com/mcollina/node-levelgraph)

A Graph database built on top of LevelUP with pattern-matching and join support.

### [LinvoDB](https://github.com/Ivshti/linvodb3)

Persistent database on top of LevelUp for Node.js/NW.js with MongoDB-style queries, Mongoose-like models and a map/reduce system.

### [PlumbDB](https://github.com/maxogden/plumbdb)

HTTP request handlers for building web services on top of LevelDB. *(Not in active development)*

### [PouchDB](http://pouchdb.com/)

PouchDB is a JavaScript library that allows you to store and query data offline, and then sync with CouchDB when online. Uses LevelUP when run in Node, and [can use any *DOWN adapter](http://pouchdb.com/adapters.html#pouchdb_in_node_js) in the browser, in Node, or [as its own server](https://github.com/pouchdb/pouchdb-server).

### [RxDB](https://github.com/pubkey/rxdb)
RxDB is an event-driven database based on pouchDB. It is optimized for reactive programming with observables.
Events and state is automatically shared between multiple browser-tabs. Queries are defined by the mongoDB mango-standard. Fields can be encrypted. It's easy to import/export the whole database or parts of it via json.
It also has an optional ORM and schemas.

### [pushdb](https://github.com/mikeal/pushdb)

A programmable database with document storage and unique indexing capabilities.

### [search-index](https://github.com/fergiemcdowall/search-index)

A persistent full text search engine for the browser and Node.js

### [tacodb](https://github.com/dominictarr/tacodb)

A responsive, Node.js-style database ideal for realtime data. Highly modular and adaptable, allowing extension with the level* module ecosystem.

### [timestreamdb](https://github.com/brycebaril/timestreamdb)

A full-featured timeseries database on top of LevelDB. Includes a library for streaming statistical operations on timeseries data including joins, aggregates, filters, and map-like operations.

### [NanoSQL](https://github.com/ClickSimply/Nano-SQL)

A small (10Kb) RDBMS abstraction on top of LevelUP that also runs in the browser with undo/redo support, immutable objects and IndexedDB persistence.

### [vertical](https://github.com/zy445566/vertical)

levelDB distributed,Server and Client!

### [level-fact-base](https://github.com/smallhelm/level-fact-base)

Store immutable facts and query them with datalog. (inspired by [Datomic](https://www.datomic.com/))










<a name="orms"></a>
## ORMs

### [Dulcimer](https://github.com/fritzy/dulcimer)

Dulcimer allows you define JSON models and then helps you manage indexes, children, foreign keys, and much more.

### [skeyma](https://github.com/jed/skeyma)

skeyma turns a ES6-like template string (like `${forumId}/${postId}`) into parse/serialize stream transforms that convert objects like `{forumId, postId, text}` into KV objects like `{key, text}` and back.










<a name="storage"></a>
## Storage back-ends

### [asyncstorage-down](https://github.com/tradle/asyncstorage-down)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) that utilizes AsyncStorage from React Native. Can be used as an alternative backend to LevelUP.

### [azureleveldown](https://github.com/richorama/azureleveldown)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) using Windows Azure Table Storage.


### [cachedown](https://github.com/mvayngrib/cachedown)

An implementation of the LevelDOWN API that wraps another leveldown instance with an lru-cache for faster gets/puts

### [dynamo-down](https://github.com/jed/dynamo-down)

An implementation of the LevelDOWN API using AWS's [DynamoDB](http://aws.amazon.com/dynamodb) as the backend.

### [FruitDOWN](https://github.com/nolanlawson/fruitdown)

Yet another IndexedDB LevelUP implementation, but optimized to run in every IndexedDB version, including Apple's.

### [indexedup](https://github.com/ricardobeat/indexedup)

Another implementation of the LevelUP API sitting in front of **IndexedDB in browsers**.

### [jsondown](https://github.com/toolness/jsondown)

A drop-in replacement for LevelDOWN that writes to a JSON file on disk. It also retains the contents of the entire JSON file in memory, so it's only really useful for debugging purposes and/or very small data stores that need just a pinch of persistence.

### [level.js](https://github.com/maxogden/level.js)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) sitting in front of **IndexedDB in browsers**. Can be used as an alternative backend to LevelUP.

### [LevelDOWN](https://github.com/rvagg/node-leveldown)

A pure C++ LevelDB binding, exposing raw LevelDB operations. The default storage engine installed when you `npm install level`. Also the default engine that [LevelUP](https://github.com/rvagg/node-levelup) looks for when you don't provide a `'db'` option.

### [leveldown-basho](https://www.npmjs.com/package/leveldown-basho)

A LevelDOWN-compatible Node.js binding for [Basho's LevelDB fork](https://github.com/basho/leveldb) (which is used in Riak).

### [LevelUP](https://github.com/rvagg/node-levelup) 

Designed to allow swappable storage back-ends using the `'db'` option.

### [localstorage-down](https://github.com/No9/localstorage-down)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) that utilizes localStorage. Supports Android, iOS, and Blackberry via PhoneGap. Can be used as an alternative backend to LevelUP.

### [MedeaDOWN](https://github.com/kesla/medeadown)
An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) using [medea](https://github.com/argo/medea) as the backend.

### [MemDOWN](https://github.com/rvagg/node-memdown)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) using a pure-memory backend. Very fast, but limited storage. Can be used as an alternative backend to LevelUP.

### [MongoDOWN](https://github.com/watson/mongodown)

A drop-in replacement for LevelDOWN that runs on MongoDB.

### [MysqlDOWN](https://github.com/kesla/mysqldown)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) using a mysql backend.

### [RedisDOWN](https://github.com/hmalphettes/redisdown)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) using a [redis](http://redis.io) backend.

### [RiakDOWN](https://github.com/nlf/riakdown)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) using a [riakpbc](https://github.com/nlf/riakpbc) backend.

### [rocksdb](https://www.npmjs.com/package/rocksdb)

A Node.js [RocksDB](http://rocksdb.org/) binding, LevelDOWN-compatible.

### [sheet-down](https://github.com/jed/sheet-down)

The LevelDOWN API over [Google Sheets](https://docs.google.com/spreadsheets).

### [SQLdown](https://github.com/calvinmetcalf/SQLdown)

An implementation of the LevelDOWN API (passes the [Abstract LevelDOWN](https://github.com/rvagg/node-abstract-leveldown) tests suite) that can use sqlite3, postgres, mysql, or websql as a backend, uses [knex](https://github.com/tgriesser/knex).












<a name="plugins"></a>
## Plugins

**Plugins** extend LevelUP in some way, providing additional functionality beyond that provided by the core.



### [byteup](https://github.com/eugeneware/byteup)

Adds the awesome [bytewise](https://github.com/deanlandolt/bytewise) sortable javascript type encoding as a native encoding for LevelUP.

### [bytewise](https://github.com/deanlandolt/bytewise)

A binary serialization which sorts bytewise for arbitrarily complex data structures, respecting typewise structured sorting efficiently.

### [changeset](https://github.com/eugeneware/changeset)

Library to diff JSON objects into atomic put and delete operations, and apply change sets to objects. Useful with Levelup/LevelDB object synchronization. 

### [jsonquery](https://npmjs.org/package/jsonquery)

Query your levelup instances with node.js streams with the mongodb query API.

``` js
myJSONStream()
.pipe(jsonquery({ val: { $and: [ { $gt: 970 }, { $gt: 950 } ] } })
.on('data', console.log);
```

### [jsonquery-engine](https://github.com/eugeneware/jsonquery-engine)

A full MongoDB query language implementation with INDEXES for querying your levelup/leveldb database.

``` js
// uses indexes
db.ensureIndex('tags');
db.ensureIndex('num');
db.query({ $and: [ { tags: 'tag1' }, { num: { $lt: 100 } } ] }); // results stream
```

### [Level TTL](https://github.com/rvagg/node-level-ttl)

Add a 'ttl' (time-to-live) option to LevelUP for `put()` and `batch()`. Entries will be automatically cleared after the specified number of milliseconds.

See also [Tiny Level TTL](#Tiny Level TTL).

### [level-atomics](https://github.com/IndigoUnited/node-level-atomics)

Adds typical atomic operations, like `insert`, `replace` and `counter` (*increment*/*decrement*) to LevelDB, and adds capacity to multiple parallel operations, like *multi gets*, *multi inserts*, and so on.

### [level-autotable](https://github.com/santoshrajan/levelup-autotable)

Auto incrementing keys. Read, write, delete fields in a record individually. Read, write, delete records.  

### [level-cache](https://github.com/Raynos/level-cache)

A caching module you can place in front of a levelup database. It will cache a subset of the database in an in-memory LRU cache based on configuration. It has an optional synchronous API which will return from the cache only.

level-cache also doubles as in memory implementation of the LevelUP interface so that it can be used in unit tests or other situations where you want mocks.

### [level-capped](https://github.com/juliangruber/level-capped)

Capped collections.

### [level-cbatch](https://github.com/kesla/level-cbatch)

Provides a chainable API for `db.batch()` 

```js
db.cbatch()
    .put('foo', 'bar')
    .del('hello')
    .exec(callback)
```

*Note: this functionality is now provided by LevelUP core**

### [level-delete-range](https://github.com/Raynos/level-delete-range)

Delete a continuous range of keys on a LevelDB.

```js
deleteRange(db, {
    start: "foo:"
    , end: "foo;"
}, cb)
```

### [level-hooks](https://github.com/dominictarr/level-hooks)

Implements a hook mechanism that allows you to intercept put, delete and batch operations on a db. You can then turn those operations into batches.

Useful if you want to turn a put into an atomic batch for say an automatic map operation.

*It is recommended that you use use level-sublevel instead of level-hooks directly*

### [level-indico](https://github.com/mariocasciaro/level-indico)

Yet another indexing plugin for your LevelDB. By providing only a low-level querying mechanism it gives you the power to build more complicated and optimized queries on top of it.

### [level-inverted-index](https://github.com/dominictarr/level-inverted-index)

Create an inverted index for full-text search.


### [level-livefeed](https://github.com/Raynos/level-livefeed)

A live query of a range in LevelDB. Returns a [streams2](https://github.com/isaacs/readable-stream) stream

```js
var stream = livefeed(db, { start: "foo:", end: "foo;" })
```

### [level-live-stream](https://github.com/dominictarr/level-live-stream)

Like `db.createReadStream()` except it's live / tailable. i.e. instead of ending, it will stay open and stream changes to the database as they are inserted.

### [level-map-merge](https://github.com/dominictarr/level-map-merge)

Like a map-reduce but simpler. Has a batch component that runs periodically, and a real-time component that fills in the gaps. Good for generating inverted indexes.

### [level-mapped-index](https://github.com/rvagg/node-level-mapped-index)

Indexes for LevelUP built on [map-reduce](https://github.com/dominictarr/map-reduce). Uses a custom indexing function for each index to parse and record index values for each entry. Provides `getBy(index, value, function (err, data) {})` and `createIndexedStream(index, value)` methods on your LevelUP instance which return lists of the original entries indexed for those index/value combinations.

### [Level-Multiply](https://github.com/rvagg/node-level-multiply)

Overload LevelUP's `get()`, `put()` and `del()` so they *also* accept multiple keys & values:

```js
  db.put({ foo: 'bar', boom: 'bang', whoa: 'dude' }, function (err) { /* .. */ })

  db.get([ 'foo', 'boom', 'whoa', 'wha' ], function (err, data) { /* .. */ })

  db.del([ 'foo', 'boom', 'whoa', 'wha' ], function (err) { /* .. */ })
```

### [level-namespace](https://github.com/kesla/level-namespace)

Split your db up into multiple namespaces. Returns a LevelUP style db object put every key is automatically namespaced.

### [level-push](https://github.com/maiah/level-push)

Saves JSON to your LevelDB using `level-set` with auto-generated UUID.

### [level-queryengine](https://github.com/eugeneware/level-queryengine)

A generic pluggable query-engine system (that supports indexes) for levelup/leveldb databases. 

### [level-range](https://github.com/juliangruber/level-range)

Find all K/V-pairs prefixed by a certain key.

```js
range(db, 'bucket:%s:', 'bucket-name').pipe(...)
```

### [level-schedule](https://github.com/juliangruber/level-schedule)

A durable job scheduler.

### [level-scuttlebutt](https://github.com/dominictarr/level-scuttlebutt#level-scuttlebutt)

Persists and query scuttlebutt documents in LevelDB.

### [level-set](https://github.com/maiah/level-set)

Saves JSON to your LevelDB. Converting your JSON to LevelDB key-value pair data structure.

### [level-static](https://github.com/dominictarr/level-static)

Use LevelDB as a static file server.

### [level-stay](https://github.com/juliangruber/level-stay)

An alternative approach to storing scuttlebutts in LevelDB.

### [level-store](https://github.com/juliangruber/level-store)

A streaming storage engine based on LevelDB.

### [level-subkey](https://github.com/snowyu/level-subkey)

The level-subkey use the path to separate sections of levelup, with hooks!
these sublevels are called dynamic subkey.
The level-subkey is modified from [level-sublevel](https://github.com/dominictarr/level-sublevel).

``` js
var db = require('level-subkey')(require('levelup')('/tmp/db'))
var stuff = db.subkey('stuff') //sublevel() function is deprecated, use subkey() instead.
var animal = stuff.subkey('animal')
var plant = stuff.subkey('plant')
animal.put("pig", value, function () {})
db.put("/stuff/animal/pig", value, function(err){}) //=animal.put("pig",...
animal.put("../plant/cucumber", value, function (err) {}) //=plant.put("cucumber",
```

### [level-sublevel](https://github.com/dominictarr/level-sublevel)

Adds the ability to create subsections that present the same API as LevelUP, but only write/read to a prefixed section, or bucket, of the key-space. Each section also has `level-hooks` installed.

### [level-superlevel](https://github.com/randymized/level-superlevel)

Sublevel partitions the database.  Superlevel adds a super level to the root partition that allows accessing the entire database. This allows things like discovering sublevels and browsing the database content without knowledge of the sublevel structure.

### [level-trigger](https://github.com/dominictarr/level-trigger)

Triggers for LevelUP. Runs an async job when a key changes. All jobs will eventually run, even across restarts!

### [level-updater](https://github.com/hughsk/level-updater)

Update keys without overlapping changes - makes it possible to implement an "atomic" incrementer, JSON merger, etc.

### [level-version](https://github.com/brycebaril/level-version)

Automatically versioned data on put. Either specify the version going in or allow it to be timestamped. By default operations act on the most recent data, or you can stream the history of a single key.

### [levelplus](https://npmjs.org/package/levelplus)

Adds atomic updates, increments, array pushes, set additions, and user-defined atomic operations to LevelUP.

### [levels](https://github.com/eugeneware/levels)

levels is a light-weight LevelDB full text search for node.js (Port of TJ's [reds](https://github.com/visionmedia/reds) redis search engine to levelup)

### [map-reduce](https://github.com/dominictarr/map-reduce)

A map reduce implementation on top of LevelDB. Allows you to define a map reduce query that will run on top of your db.

The map reduces are incremental, and you can query the results in real-time

### [map-reduce-chained](https://github.com/ryanramage/map-reduce-chained)

Extends map-reduce and level-mapped-index to provide easy to setup chained map reduce. An example use case is to find the top 10 values after a reduce.

### [msgpackup](https://github.com/eugeneware/msgpackup)

Adds the [msgpack](https://github.com/msgpack/msgpack) more efficient JSON serialization format as a native encoding for LevelUP.

### [path-engine](https://github.com/eugeneware/path-engine)

Query your levelup/leveldb engine using a javascript property path array syntax with INDEXES.

``` js
db.ensureIndex('car.make');
db.query(['car', 'make', 'Toyota']); // results stream
```

### [q-level](https://github.com/mvayngrib/q-level)

levelup with Q promises

```js
db.batch([
    { type: 'put', key: 'a', value: 1 },
    { type: 'put', key: 'b', value: 2 },
    { type: 'put', key: 'c', value: 3 }
  ])
  .then(function() {
    return db.createReadStream()
  })
  .progress(function(data) {
    console.log(data)
  })
  .then(function() {
    return db.close()
  })
```


### [subindex](https://github.com/eugeneware/subindex)

Generic pluggable indexing system for leveldb/levelup.
``` js
db.ensureIndex('car.make');
db.getBy('car.make', 'Toyota');
db.dropIndex('car.make');
```

### [Tiny Level TTL](https://github.com/ArtskydJ/tiny-level-ttl)

A levelup plugin that enforces a time to live (TTL) on a given (sub)database. Supports `level-sublevel` 5 & 6, and `level-spaces`. Also respects `level-lock` locks.

See also [Level TTL](#Level TTL).



























### Replication

### [level-2pc](https://github.com/hij1nx/level-2pc)

A two-phase commit protocol.

### [level-couch-sync](https://github.com/dominictarr/level-couch-sync)

Replicate from CouchDB to LevelDB.

### [level-master](https://github.com/dominictarr/level-master)

Master-Slave replication for LevelUP.

### [level-merkle](https://github.com/dominictarr/level-merkle)

Uses [merkle-trees](http://en.wikipedia.org/wiki/Merkle_tree) to replicate data sets.
Data must be sets, and currently, deletes are not supported.

### [level-replicate](https://github.com/dominictarr/level-replicate)

master-master replication with levelup. Implements scuttlebutt style handshake and then syncs data, then replicates real time changes.

### [level-replicator](https://github.com/hij1nx/level-replicator)

master-master replication, same goal as `level-replicate` but different approach.













<a name="modules"></a>
## Modules

**Modules** use LevelUP in some way, or provide useful external functionality, rather than specifically extending it.

### [cursor](https://github.com/kordon/cursor)

stream cursor to iterate through a ReadStream / KeyStream / ValueStream. e.g. `db.createReadStream().pipe(cursor.all(function (e, data) {}))`

### [gun-level](https://github.com/PsychoLlama/gun-level)

Sync graph-style data real-time between browsers and servers.

### [inverted-index](https://github.com/kordon/inverted)

Inverted index built upon LevelUP

### [level-array](https://github.com/juliangruber/level-array)

The array datatype inside leveldb.

### [level-average](https://github.com/juliangruber/level-average)

Calculate rolling averages in a LevelDB.

### [level-co](https://github.com/juliangruber/level-co)

LevelUP wrappers for co.

### [level-delete-stream](https://github.com/juliangruber/level-delete-stream)

A deleteStream for LevelUp.

### [level-encoding](https://github.com/Raynos/level-encoding)

Implements the encoding logic of a LevelUP-style database interface.

### [level-exists](https://github.com/juliangruber/level-exists)

Check if a datum exists without reading its value.

### [level-fs](https://github.com/juliangruber/level-fs)

Node's fs module with leveldb as backend

### [level-geospatial](https://github.com/richorama/level-geospatial)

Store key values pairs with lat/lon coordinates, and query using a radius.

### [level-index-update](https://github.com/binocarlos/level-index-update)

A module to remove the old indexes in the same batch as the new ones are inserted

### [level-jobs](https://github.com/pgte/level-jobs)

Job Queue in LevelDB for Node.js.

### [level-list](https://github.com/juliangruber/level-list)

Map lists of data stored in a LevelDB to DOM elements.

### [level-live-cache](https://github.com/juliangruber/level-live-cache)

An in-memory cache that keeps up to date with its source.

### [level-lru-cache](https://github.com/kemitchell/level-lru-cache.js)

Simple LRU cache

### [level-methods](https://github.com/Wayla/level-methods)

Useful meta information about levelup methods.

### [level-mirror](https://github.com/juliangruber/level-mirror)

Mirror and optionally transform data from one sublevel into another.

### [level-move](https://github.com/juliangruber/level-move)

Move a value to another key, inside a LevelDB.

### [level-nearby-stream](https://github.com/juliangruber/level-nearby-stream)

Stream in nearby places using the browser's geolocation and level-places.

### [level-object](https://github.com/juliangruber/level-object)

Store objects in leveldb.

### [level-paginate](https://github.com/juliangruber/level-paginate)

Streaming pagination for leveldb.

### [level-party](https://github.com/substack/level-party)

Open a leveldb handle multiple times.

### [level-path-index](https://github.com/binocarlos/level-path-index)

Index properties of items that live in a tree of materialized paths

### [level-places](https://github.com/Wayla/level-places)

Store and retrieve places near a lat/long pair.

### [level-queue-type](https://github.com/mcollina/level-queue-type)

The queue datatype inside leveldb.

### [level-reactive](https://github.com/juliangruber/level-reactive)

Reactive templating for data stored in a LevelDB.

### [level-sec](https://github.com/juliangruber/level-sec)

High-level API for creating secondary indexes.

### [level-secondary](https://github.com/juliangruber/level-secondary)

Create and query secondary indexes.

### [level-serve](https://github.com/Wayla/level-serve)

Streaming static file server based on LevelDB.

### [level-session](https://github.com/rvagg/node-level-session)

Framework-agnostic, LevelDB-backed web server session manager.

### [level-socket](https://github.com/maxogden/level-socket)

Backend server that exposes a level over authenticated cross domain websockets

### [level-sql](https://github.com/hij1nx/level-sql)

An SQL front end for level-* databases.

### [level-sublevel-stream](https://github.com/juliangruber/level-sublevel-stream)

Find all the sublevels of a given database, not requiring them to be in memory already.

### [level-subtree](https://github.com/hij1nx/level-subtree)

Generate a tree from the sublevels of a leveldb, useful when there is no manifest.

### [level-sum](https://github.com/juliangruber/level-sum)

Calculate sums in a LevelDB and get live updates.

### [level-tree](https://github.com/calvinmetcalf/level-tree)

Geospatial indexing for GeoJSON in LevelDB

### [level-trie](https://github.com/juliangruber/level-trie)

The TRIE data structure and search algorithm, on top of leveldb.

### [level-user](https://github.com/maxogden/level-user)

Client side library for authenticating with and moving data over a level-socket

### [levelup-iterator](https://github.com/mirkokiefer/levelup-iterator)

Use async iterators instead of readable streams to traverse the database.

### [LevelTTLCache](https://github.com/rvagg/level-ttl-cache)

A pass-through cache for arbitrary objects or binary data using LevelDB, expired by a TTL.

### [MemDB](https://github.com/juliangruber/memdb)

LevelUp + MemDown.

### [multilevel](https://github.com/juliangruber/multilevel)

Expose a LevelDB over the network.

### [multilevel-http](https://github.com/juliangruber/multilevel-http)

Access a LevelDB instance from multiple processes via HTTP.

### [pull-level](https://github.com/dominictarr/pull-level)

[pull-stream](https://github.com/dominictarr/pull-stream) interface to LevelDB.
(implement read streams, write streams, and realtime (tail/live) reads)

### [range-bucket](https://github.com/dominictarr/range-bucket)

Small module to define a range of keys to use a LevelDB keys.

### [range-index](https://github.com/kordon/range)

Range indexes for LevelDB

### [string-range](https://github.com/dominictarr/string-range)

Manipulate string ranges for `db.createReadStream()` 

### [suckit](https://github.com/deoxxa/suckit)

Stream data into LevelDB via [level-store](https://github.com/juliangruber/level-store) over HTTP.


























<a name="write-streams"></a>
## write-streams

### [level-batch-stream](https://github.com/jcrugzz/level-batch-stream)

A stream interface for executing batches into any `levelup` instance passed in. Expects a stream of arrays or single of batch objects (e.g `{ type: put, key: 'hello', value: 'world' }`). Best when used in conjunction with [`batch-stream`](https://github.com/segmentio/batch-stream) or [`byte-stream`](https://github.com/maxogden/byte-stream) for tweaking batch size and [`concurrent-writable`](https://github.com/jcrugzz/concurrent-writable) to tweak the concurrent writes to the database.

### [level-write-stream](https://github.com/Raynos/level-write-stream)

The `db.createWriteStream()` interface factored out into a separate module. Only requires
`db.put()` and `db.batch()`. Useful to implement a LevelUP style interface or with
[LevelDOWN](https://github.com/rvagg/node-leveldown)

### [level-writestream](https://github.com/pgte/level-writestream)

Streams2-compliant write stream for LevelUP.

### [level-ws](https://github.com/Level/level-ws)
`level-ws` was extracted from the core LevelUP at version 0.18.0 and provides the most basic general-case WriteStream for LevelUP.












<a name="tools"></a>
## Tools

### [lev](https://github.com/hij1nx/lev)

A CLI REPL interface for LevelDB. Useful for exploring your LevelDB stores.

### [level-benchmarks](https://www.npmjs.com/package/level-benchmarks)

Run benchmarks against levelup-compatible engines

### [leveldb-repl](https://github.com/lapwinglabs/leveldb-repl)

Super simple REPL for LevelDB. Supports filter globbing.

### [levelhud](https://github.com/ricardobeat/levelhud)

LevelDB GUI with an interactive console.

### [levelweb](https://github.com/hij1nx/levelui)

A LevelDB GUI. Includes simple data visualization tools.