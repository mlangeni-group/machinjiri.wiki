# Machinjiri Database Component

The Machinjiri database component provides a shared PDO connection layer for
MySQL, PostgreSQL, SQLite, custom PDO DSNs, and MongoDB. It supports prepared
queries, read replicas, deterministic sharding, connection pooling, and
transactions.

The main entry point is:

```php
Mlangeni\Machinjiri\Core\Database\DatabaseConnection
```

Configuration is loaded through
`Mlangeni\Machinjiri\Core\Database\Config\DatabaseConfiguration`.

> [!IMPORTANT]
> The SQL API currently uses PDO. `DatabaseConnection::executeQuery()` is for
> SQL drivers; use `DatabaseConnection::getInstance()` for the MongoDB client.

## Table of contents

- [Requirements](#requirements)
- [How it works](#how-it-works)
- [Component map](#component-map)
- [Configuration](#configuration)
- [Beginner usage](#beginner-usage)
- [SQL QueryBuilder](#sql-querybuilder)
- [MongoQueryBuilder](#mongoquerybuilder)
- [Query caching and prefetch](#query-caching-and-prefetch)
- [Schema builder and Blueprint](#schema-builder-and-blueprint)
- [Column definitions](#column-definitions)
- [Migrations](#migrations)
- [Seeders](#seeders)
- [Factories and sample data](#factories-and-sample-data)
- [Grammars](#grammars)
- [Query parameters](#query-parameters)
- [Fetching results](#fetching-results)
- [Transactions](#transactions)
- [Connection lifecycle](#connection-lifecycle)
- [Read replicas](#read-replicas)
- [Sharding](#sharding)
- [Connection pooling](#connection-pooling)
- [SQLite](#sqlite)
- [MongoDB](#mongodb)
- [Custom PDO drivers](#custom-pdo-drivers)
- [Error handling](#error-handling)
- [Advanced usage](#advanced-usage)
- [Security guide](#security-guide)
- [Troubleshooting](#troubleshooting)
- [API reference](#api-reference)

## Requirements

- PHP 8.4 or newer
- PDO
- A PDO extension matching the SQL driver:
  - `pdo_mysql`
  - `pdo_pgsql`
  - `pdo_sqlite`
- Optional:
  - `mongodb/mongodb` for MongoDB

The SQL connection factory is defined in
`Mlangeni\Machinjiri\Core\Database\Connection\Factory`.

## How it works

```text
Application
    |
    v
DatabaseConnection
    |
    +-- Resolver       -> selects primary, replica, or shard
    +-- Factory        -> creates PDO or MongoDB connections
    +-- Pool           -> borrows and releases PDO connections
    +-- TransactionManager -> owns the active transaction connection
    +-- PdoQueryRunner -> prepares and executes SQL
```

The component stores process-wide connection state in
`Mlangeni\Machinjiri\Core\Database\Connection\State`. A normal application
request should configure the database once, use the static API, and let the
framework provider manage shutdown.

## Component map

| Area | Main classes | Purpose |
| --- | --- | --- |
| Configuration | `Config\DatabaseConfiguration` | Loads and validates the selected database config |
| Connections | `DatabaseConnection`, `Connection\Pool`, `Connection\Resolver`, `Connection\TransactionManager` | Configures, routes, borrows, and manages database connections |
| SQL building | `Builders\QueryBuilder`, `Builders\ColumnBuilder` | Builds SQL queries, writes, aggregates, and lower-level schema statements |
| MongoDB building | `Builders\MongoQueryBuilder` | Builds collection reads and writes for MongoDB |
| Schema | `Schema\Blueprint` | Defines columns, keys, indexes, and basic table operations |
| SQL dialects | `Grammars\Grammar`, `MySqlGrammar`, `PostgresGrammar`, `SQLiteGrammar` | Compiles database-specific types and DDL fragments |
| Migrations | `Migrations\MigrationCreator`, `Migrations\MigrationHandler` | Generates, tracks, applies, and rolls back migration files |
| Seeding | `Seeder\Seeder`, `Seeder\SeederManager` | Defines and runs repeatable data seeders |
| Factories | `Factory\Factory`, `Factory\ModelFactory`, `Factory\FactoryManager` | Generates fake data and optionally persists records |
| Caching | `Caching\CachedQueryBuilder`, `Caching\PrefetchManager` | Decorates queries with caching and runs cache warmers |
| Contracts | `Contracts\FactoryInterface` | Defines the generated file-based factory contract |

## Configuration

Database configuration belongs in `config/core/database.php` in this project.

### SQLite example

```php
<?php

return [
    'default' => 'sqlite',
    'prefetch' => false,

    'connections' => [
        'sqlite' => [
            'driver' => 'sqlite',
            'database' => env('DB_SQLITE_DATABASE', database_path('test.sqlite')),
        ],
    ],
];
```

PDO SQLite may create the file when the path's parent directory exists and is
writable. The configuration object's explicit `valdateSQliteCfg()` helper
requires an existing file, but the connection factory does not call that
helper automatically.

### MySQL example

```php
<?php

return [
    'default' => 'mysql',
    'prefetch' => false,

    'connections' => [
        'mysql' => [
            'driver' => 'mysql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', 3306),
            'database' => env('DB_DATABASE', 'app'),
            'username' => env('DB_USERNAME', 'app'),
            'password' => env('DB_PASSWORD', ''),
            'charset' => env('DB_CHARSET', 'utf8mb4'),
            'options' => [],
            'replicas' => [],
            'shards' => [],
        ],
    ],
];
```

### PostgreSQL example

```php
<?php

return [
    'default' => 'pgsql',
    'prefetch' => false,

    'connections' => [
        'pgsql' => [
            'driver' => 'pgsql',
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PGSQL_PORT', 5432),
            'database' => env('DB_DATABASE', 'app'),
            'username' => env('DB_USERNAME', 'app'),
            'password' => env('DB_PASSWORD', ''),
            'options' => [],
            'replicas' => [],
            'shards' => [],
        ],
    ],
];
```

The configuration keys at the top level are:

| Key | Purpose |
| --- | --- |
| `default` | Active connection name and supported driver |
| `prefetch` | Enables framework database prefetch support |
| `connect-multiple` | Declares that multiple connection definitions are available |
| `pool` | Connection-pool settings |
| `connections` | Driver-specific connection definitions |

Supported drivers are `mysql`, `pgsql`, `sqlite`, `mongodb`, and `custom`.

`DatabaseConfiguration` is constructed with the framework `Container` and
loads its `database` configuration. It exposes:

| Method | Description |
| --- | --- |
| `getDriver()` | Current default driver |
| `getConnCfg()` | Active connection options |
| `getCfg()` | Full database configuration array |
| `getPoolCfg()` | Pool configuration array |
| `useMultipleConns()` | `connect-multiple` setting |
| `prefetch()` | Parsed prefetch setting |
| `setDriver($driver)` | Selects another supported configured driver |

It also contains legacy validation methods named `valdateMySQLCfg()` and
`valdateSQliteCfg()` (spelling as implemented). They are not automatically
invoked as part of normal connection creation; validate connection details
through application configuration and test the actual PDO connection.

## Beginner usage

In an application bootstrapped by Machinjiri, the database provider normally
creates and configures `DatabaseConnection` automatically.

### Run a query

```php
use Mlangeni\Machinjiri\Core\Database\DatabaseConnection;

$statement = DatabaseConnection::executeQuery(
    'SELECT id, name, email FROM users WHERE active = :active',
    ['active' => 1]
);

$users = $statement->fetchAll();
```

### Insert data

```php
DatabaseConnection::executeQuery(
    'INSERT INTO users (name, email) VALUES (:name, :email)',
    [
        'name' => 'Ada Lovelace',
        'email' => 'ada@example.com',
    ]
);
```

MySQL and SQLite commonly expose the generated primary key after an insert
through PDO:

```php
$connection = DatabaseConnection::getInstance();
$connection->lastInsertId();
```

Do not combine direct borrowing with `executeQuery()` and assume the direct
borrowed connection is transaction-bound. When a transaction is active,
`executeQuery()` uses the transaction connection automatically.

### Update data

```php
$statement = DatabaseConnection::executeQuery(
    'UPDATE users SET active = :active WHERE id = :id',
    [
        'active' => 0,
        'id' => 42,
    ]
);

echo $statement->rowCount();
```

### Delete data

```php
$statement = DatabaseConnection::executeQuery(
    'DELETE FROM users WHERE id = :id',
    ['id' => 42]
);

echo $statement->rowCount();
```

## Query parameters

`executeQuery()` prepares the SQL and calls `PDOStatement::execute()` with the
supplied parameter array.

Use positional parameters:

```php
$statement = DatabaseConnection::executeQuery(
    'SELECT * FROM users WHERE email = ?',
    ['ada@example.com']
);
```

Use named parameters:

```php
$statement = DatabaseConnection::executeQuery(
    'SELECT * FROM users WHERE email = :email',
    ['email' => 'ada@example.com']
);
```

Named parameters can be passed either as an associative array or as a
convenience array. Positional PDO behavior is driver and statement dependent,
so named parameters are recommended for readability.

Never concatenate user input into SQL:

```php
// Unsafe
"SELECT * FROM users WHERE email = '{$email}'"

// Safe
'SELECT * FROM users WHERE email = :email'
```

## Fetching results

`executeQuery()` returns `PDOStatement`. The default fetch mode is associative
`PDO::FETCH_ASSOC` unless overridden in the connection `options`.

```php
$statement = DatabaseConnection::executeQuery(
    'SELECT id, name FROM users'
);

while ($row = $statement->fetch()) {
    echo $row['name'], PHP_EOL;
}

$statement = DatabaseConnection::executeQuery('SELECT COUNT(*) AS total FROM users');
$row = $statement->fetch();
echo $row['total'];
```

Reset or use separate statements when changing fetch modes:

```php
$statement->setFetchMode(PDO::FETCH_OBJ);
$user = $statement->fetch();
echo $user->name;
```

## Transactions

Transactions use one process/request-level connection.

```php
use Mlangeni\Machinjiri\Core\Database\DatabaseConnection;

DatabaseConnection::beginTransaction();

try {
    DatabaseConnection::executeQuery(
        'UPDATE accounts SET balance = balance - :amount WHERE id = :id',
        ['amount' => 100, 'id' => 1]
    );

    DatabaseConnection::executeQuery(
        'UPDATE accounts SET balance = balance + :amount WHERE id = :id',
        ['amount' => 100, 'id' => 2]
    );

    DatabaseConnection::commit();
} catch (Throwable $exception) {
    DatabaseConnection::rollback();
    throw $exception;
}
```

Rules:

- Calling `beginTransaction()` twice throws an error.
- Every query executed while a transaction is active uses that transaction
  connection.
- A transaction cannot switch to another shard.
- Always commit or roll back on every exit path.
- A rollback releases the transaction connection.

## Connection lifecycle

### Automatic connection pooling

Use `withConnection()` when you need raw PDO access:

```php
$names = DatabaseConnection::withConnection(function (PDO $connection) {
    return $connection
        ->query('SELECT name FROM users')
        ->fetchAll(PDO::FETCH_COLUMN);
});
```

The connection is released automatically in `finally`, even if the callback
throws.

### Direct borrowing

```php
$connection = DatabaseConnection::getInstance();

try {
    $statement = $connection->prepare('SELECT * FROM users');
    $statement->execute();
} finally {
    DatabaseConnection::releaseConnection($connection);
}
```

Only release connections that this component borrowed or that you create under
a pooling callback. Releasing an unknown PDO object is harmless, but the
provided connection should still be used for a single coherent operation.

## Read replicas

Configure replicas as a list of connection-option overrides:

```php
'replicas' => [
    [
        'host' => 'db-read-1.example',
        'port' => 3306,
        'username' => 'reader',
        'password' => 'secret',
        'database' => 'app',
    ],
    [
        'host' => 'db-read-2.example',
        'port' => 3306,
        'username' => 'reader',
        'password' => 'secret',
        'database' => 'app',
    ],
],
```

Each replica inherits the primary connection values and overrides only the keys
it defines.

By default, `executeQuery()` sends a statement to a replica if:

- at least one replica exists,
- the SQL begins with `SELECT`, `SHOW`, `DESCRIBE`, `DESC`, or `EXPLAIN`,
- the statement does not contain a locking or read-side-effect pattern.

Unsafe or write-like SQL remains on the primary. Examples include:

- `INSERT`
- `UPDATE`
- `DELETE`
- `SELECT ... FOR UPDATE`
- `SELECT ... LOCK IN SHARE MODE`
- SQL containing `NEXTVAL(` or `LAST_INSERT_ID()`

Replica selection alternates in round-robin order for each route.

For raw access, request a replica explicitly:

```php
$replica = DatabaseConnection::getInstance(null, true);
```

Replica lag may make a read immediately after a write incorrect. Use a primary
connection or transaction for read-after-write consistency.

## Sharding

Configure shards as a list:

```php
'shards' => [
    ['database' => 'app_shard_0'],
    ['database' => 'app_shard_1', 'host' => 'shard-db.example'],
],
```

Pass a stable tenant, account, or entity key:

```php
DatabaseConnection::executeQuery(
    'SELECT * FROM users WHERE tenant_id = :tenant_id',
    ['tenant_id' => 123],
    'tenant-123'
);
```

The shard index is deterministic:

```text
SHA-256(shard key) -> first 8 hexadecimal digits
                    -> modulo number of shards
```

The same key always selects the same configured shard. Shards inherit the
primary connection settings; each shard entry can override fields such as
`host`, `port`, `database`, `username`, or `password`.

Sharding requires:

- a non-empty list of shards,
- a list that is not associative,
- a shard key passed to `executeQuery()` or `getInstance()`.

## Connection pooling

Pooling is disabled unless the `pool` section is configured.

```php
'pool' => [
    'enabled' => true,
    'max_connections' => 20,
    'min_connections' => 2,
    'idle_timeout' => 60,
    'wait_timeout' => 5,
    'persistent' => false,
],
```

| Option | Default | Meaning |
| --- | --- | --- |
| `enabled` | `false` | Enables pooling |
| `max_connections` | `10` | Maximum borrowed connections |
| `min_connections` | `2` | Target minimum retained at shutdown |
| `idle_timeout` | `60` | Intended idle lifetime in seconds |
| `wait_timeout` | `5` | Maximum wait for a borrowed connection |
| `persistent` | `false` | Requests PDO persistent connections |

Persistent PDO connections are disabled automatically for SQLite.

When pooling is enabled, a connection is matched to the primary, replica,
shard, and driver route that created it. Dead connections are discarded.

> [!NOTE]
> `setConfig()` initializes pooling settings before constructing the
> connection. Direct construction with `new DatabaseConnection($dbCfg)` uses
> the configuration state but does not itself apply the `pool` settings.

The pool currently creates no background idle timeout worker. `idleTimeout`
is stored but the current pool implementation does not remove a connection
based on idle age. Pool shutdown trims excess idle connections toward
`minConnections`.

When `enabled` is false, one connection is cached per resolved route in
`simpleConnections` and reused for the lifetime of the component.

## SQLite

Set the database path in configuration:

```php
'sqlite' => [
    'driver' => 'sqlite',
    'database' => '/absolute/path/to/application.sqlite',
],
```

Or set the process-wide SQLite path:

```php
DatabaseConnection::setPath('/absolute/path/to/application.sqlite');
```

For SQLite borrowing, `Factory` uses `State::$path` as the database path when it
is set. The resolver and shard configuration do not add SQLite host/port
configuration.

Do not use persistent PDO options for SQLite; persistent connections are
automatically disabled for the SQLite factory.

## MongoDB

Add a supported MongoDB connection:

```php
'mongodb' => [
    'driver' => 'mongodb',
    'host' => '127.0.0.1',
    'port' => 27017,
    'database' => 'app',
    'username' => null,
    'password' => null,
    'uri' => null,
    'options' => [],
],
```

Retrieve the singleton `MongoDB\Client`:

```php
$client = DatabaseConnection::getInstance();
$collection = $client->selectDatabase('app')->selectCollection('users');

$cursor = $collection->find(['active' => true]);
```

The MongoDB factory is lazy. It creates the client on the first call to
`getInstance()`.

## Custom PDO drivers

Custom drivers require a PDO DSN:

```php
'custom' => [
    'driver' => 'custom',
    'dsn' => 'odbc:Database=app',
    'username' => 'app',
    'password' => 'secret',
    'options' => [],
],
```

Set `default` to `custom`, then:

```php
$pdo = DatabaseConnection::getInstance();
```

The custom factory does not construct a SQL string around the DSN. The DSN
must be valid for the PDO extension and server installed in the environment.

## Error handling

Configuration, connection, and query failures use framework database
exceptions.

```php
use Mlangeni\Machinjiri\Core\Exceptions\DatabaseException;

try {
    DatabaseConnection::executeQuery(
        'INSERT INTO users (email) VALUES (:email)',
        ['email' => 'ada@example.com']
    );
} catch (DatabaseException $exception) {
    error_log($exception->getMessage());
    throw $exception;
}
```

The component maps PDO exceptions to database exceptions. It does not hide
details from the exception message. Avoid exposing raw exception text to
untrusted API users or browser responses.

## Advanced usage

### Request a specific route

```php
$readConnection = DatabaseConnection::getInstance('tenant-123', true);
$writeConnection = DatabaseConnection::getInstance('tenant-123', false);
```

For SQL queries, prefer passing the shard key directly:

```php
$statement = DatabaseConnection::executeQuery(
    'SELECT * FROM orders WHERE tenant_id = :tenant_id',
    ['tenant_id' => 123],
    'tenant-123'
);
```

### Override PDO options

```php
'options' => [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
],
```

The factory first creates secure defaults and then replaces them with user
supplied `options` using `array_replace()`. A caller may deliberately change
fetch or PDO emulation behavior, so verify changes for the active driver.

### Use SQL grammars

The database component includes MySQL and PostgreSQL SQL grammars.

```php
use Mlangeni\Machinjiri\Core\Database\DatabaseConnection;

$grammar = DatabaseConnection::getGrammar();

$createSql = $grammar->compileCreateTable('users', [
    'id INTEGER PRIMARY KEY',
    'email VARCHAR(255)',
]);
```

`getGrammar()` returns `PostgresGrammar` for `pgsql` and `MySqlGrammar` for all
other non-PostgreSQL default cases. It is primarily useful for schema and
migration code.

### Query events

`PdoQueryRunner` emits a `query.executed` database event after a successful
prepared statement execution. The event payload contains:

```php
[
    'query' => $sql,
    'params' => $params,
]
```

Do not log parameters containing passwords, tokens, or personal data.

## Security guide

- Always use prepared statements for runtime values.
- Do not put untrusted SQL identifiers into a query.
- Validate and allow-list table names and column names before grammar or SQL
  interpolation.
- Keep database credentials in environment variables.
- Do not commit `.env` or credential files.
- Use a least-privilege database account.
- Enable TLS if the database server is reachable over an untrusted network.
- Avoid exposing database exception messages directly to clients.
- Never log complete parameter arrays by default.
- Explicitly pin reads to the primary when read-after-write consistency matters.

## Troubleshooting

### `DatabaseConnection has not been configured`

Create the database configuration and call the framework provider or
`DatabaseConnection::setConfig()` before executing a query.

```php
$database = new DatabaseConfiguration($container);
DatabaseConnection::setConfig($database);
```

### `Database configuration must specify a 'driver'`

Ensure `default` exists and names a key in `connections`, and ensure that key's
`driver` is set.

### `Config for mysql not set`

The configuration key in `connections` must match `default`.

For example:

```php
'default' => 'mysql',
'connections' => [
    'mysql' => [
        // ...
    ],
],
```

### `A shard key requires 'shards'`

Do not pass a shard key unless `shards` is configured as a non-empty indexed
array.

### `Database 'replicas' must be a list`

Use an indexed list of arrays:

```php
'replicas' => [
    ['host' => 'read-1.example'],
    ['host' => 'read-2.example'],
],
```

Do not use an associative array such as:

```php
'replicas' => [
    'first' => ['host' => 'read-1.example'],
],
```

### `Cannot unserialize a singleton`

Do not serialize or unserialize `DatabaseConnection`. It intentionally rejects
unserialization.

### `A transaction is already active`

Commit or roll back the current transaction before starting another.

### `A transaction cannot execute queries on a different shard`

Pass the same shard key to the transaction and all queries in the transaction.

### `No free connection available`

Increase `max_connections`, reduce connection hold time, or set a larger
`wait_timeout`. The pool can also discard dead connections.

### SQLite file was not found

Create the database file or point `database` at an existing SQLite file.
Check the absolute path and process permissions.

### PDO driver is missing

Install the PDO extension for the selected database and restart PHP-FPM or the
PHP CLI process.

## API reference

### Static methods

| Method | Returns | Description |
| --- | --- | --- |
| `setConfig(DatabaseConfiguration)` | `DatabaseConnection` | Applies configuration and constructs the singleton |
| `setPath(string)` | `void` | Sets the SQLite database path |
| `getInstance(?shardKey, bool readOnly)` | `PDO\|MongoDB\Client` | Borrows a PDO connection or returns the MongoDB client |
| `releaseConnection(PDO)` | `void` | Returns a PDO connection to the pool |
| `withConnection(callable, ?shardKey, bool readOnly)` | `mixed` | Safely borrows and releases PDO around a callback |
| `executeQuery(string sql, array params, ?shardKey)` | `PDOStatement` | Runs a prepared SQL statement |
| `beginTransaction(?shardKey)` | `void` | Begins a transaction |
| `commit()` | `void` | Commits and releases the active transaction |
| `rollback()` | `void` | Rolls back and releases the active transaction |
| `getDriver()` | `string` | Returns the active driver |
| `getGrammar()` | `Grammar` | Returns MySQL or PostgreSQL grammar |
| `shutdown()` | `void` | Releases and trims pooled connections |

### `executeQuery`

```php
executeQuery(
    string $sql,
    array $params = [],
    string|int|null $shardKey = null
): PDOStatement
```

- Active transaction: executes against the transaction connection.
- Shard mismatch in an active transaction: throws `DatabaseException`.
- Otherwise: borrows a connection and automatically releases it.
- Read statement: may route to a replica.
- Write statement: routes to the primary.

### `withConnection`

```php
withConnection(
    callable $callback,
    string|int|null $shardKey = null,
    bool $readOnly = false
): mixed
```

The callback receives a borrowed `PDO` connection. The component always runs
the release step in `finally`.

### `beginTransaction`

```php
beginTransaction(string|int|null $shardKey = null): void
```

The shard key resolves the transaction route and is enforced for every later
query.

## Implementation limits

Be aware of the following current behaviors:

- Pool idle timeout cleanup is not yet implemented, despite configuration
  storing `idle_timeout`.
- Pool minimum connection prewarming is not implemented.
- MongoDB is not supported by `executeQuery()`; use `getInstance()` and the
  MongoDB client API.
- `getGrammar()` defaults to MySQL grammar for drivers other than `pgsql`.
- The transaction manager owns a single active transaction per process/request.
- Pool state is process-wide and should be reviewed before using under a
  persistent application server.

## SQL QueryBuilder

`Mlangeni\Machinjiri\Core\Database\Builders\QueryBuilder` builds and executes
SQL through `DatabaseConnection`. Configure the database before constructing
one, because the builder gets its grammar during construction.

```php
use Mlangeni\Machinjiri\Core\Database\Builders\QueryBuilder;

$users = QueryBuilder::builder('users')
    ->select(['id', 'name', 'email'])
    ->where('active', '=', true)
    ->whereNull('deleted_at')
    ->orderBy('name')
    ->limit(20)
    ->get();
```

`new QueryBuilder('users')` and `QueryBuilder::builder('users')` are equivalent.
The builder is fluent: methods that shape the query return the same builder;
`get()`, `first()`, `execute()`, and aggregates execute it.

### Selecting and filtering

```php
$query = QueryBuilder::builder('users')
    ->select(['id', 'name'])
    ->where('active', '=', true)
    ->orWhere('role', '=', 'admin')
    ->whereIn('status', ['trial', 'paid'])
    ->whereNull('deleted_at')
    ->orderBy('created_at', 'DESC')
    ->limit(25)
    ->offset(50);

$rows = $query->get();
$first = QueryBuilder::builder('users')->where('id', '=', 42)->first();
```

Supported SQL query methods:

| Method | Behavior |
| --- | --- |
| `select(array $columns = ['*'])` | Select columns |
| `distinct()` | Adds `DISTINCT` to the selection |
| `join($table, $first, $operator, $second, $type = 'INNER')` | Adds a join condition |
| `leftJoin($table, $first, $operator, $second)` | Adds a left join |
| `where($column, $operator, $value, $boolean = 'AND')` | Adds a basic or nested condition |
| `orWhere($column, $operator, $value)` | Adds an OR condition |
| `whereIn($column, $values, $boolean = 'AND')` | Adds an `IN` condition |
| `whereNull($column, $boolean = 'AND')` | Adds an `IS NULL` condition |
| `whereDateRange($column, $start, $end, $boolean = 'AND')` | Adds inclusive lower/upper date bounds |
| `whereCurrentWeek($column, $boolean = 'AND')` | Filters current week, Monday through Sunday |
| `whereCurrentMonth($column, $boolean = 'AND')` | Filters current calendar month |
| `whereCurrentYear($column, $boolean = 'AND')` | Filters current calendar year |
| `groupBy($column)` | Adds one group-by column |
| `orderBy($column, $direction = 'ASC')` | Adds ordering; non-`ASC` directions become `DESC` |
| `limit($limit)` | Sets limit |
| `offset($offset)` | Sets offset |
| `onShard($shardKey)` | Selects a shard for this query |
| `get()` | Returns all selected rows as an array |
| `first()` | Returns the first row or `null` |
| `execute(string $sql = '')` | Executes the current action or supplied SQL and returns rows/write metadata |
| `insert(array $data)` | Configures a single-row insert |
| `update(array $data)` | Configures an update |
| `delete()` | Configures a delete |

Nested where clauses take a closure that receives a builder:

```php
$rows = QueryBuilder::builder('users')
    ->where(function (QueryBuilder $query) {
        $query->where('role', '=', 'admin')
              ->orWhere('role', '=', 'editor');
    })
    ->where('active', '=', true)
    ->get();
```

Joins accept SQL expressions for the join columns:

```php
$rows = QueryBuilder::builder('posts')
    ->select(['posts.id', 'posts.title', 'users.name'])
    ->leftJoin('users', 'posts.user_id', '=', 'users.id')
    ->get();
```

Like raw SQL, column, table, join, and order identifiers are interpolated into
the generated SQL rather than bound as values. Only use trusted identifiers,
and allow-list any identifier that is selected dynamically.

### Read queries, aggregates, and writes

```php
$numberOfUsers = QueryBuilder::builder('users')->where('active', '=', true)->count();
$total = QueryBuilder::builder('orders')->sum('total');
$average = QueryBuilder::builder('orders')->avg('total');
$lowest = QueryBuilder::builder('orders')->min('total');
$highest = QueryBuilder::builder('orders')->max('total');
```

`count($column = '*', $distinct = false)` returns an integer. `sum()`, `avg()`,
`min()`, and `max()` return the database aggregate value (or `null` when the
result is absent).

```php
$insert = QueryBuilder::builder('users')
    ->insert(['name' => 'Ada', 'email' => 'ada@example.com'])
    ->execute();

$update = QueryBuilder::builder('users')
    ->where('id', '=', 42)
    ->update(['active' => false])
    ->execute();

$delete = QueryBuilder::builder('users')
    ->where('id', '=', 42)
    ->delete()
    ->execute();
```

For a SELECT, `execute()` returns an array of rows. For an insert, update, or
delete, it returns an array with `rowCount` and `lastInsertId`. The builder
clears its internal state after execution, so create a new builder for another
logical query. `insert()` accepts one associative row; bulk insert is not
implemented by this method.

`onShard()` applies to the next execution only. The builder resets that key
afterward. The transaction behavior and read-replica classification are the
same as `DatabaseConnection::executeQuery()`.

### SQL Builder limitations

- Identifiers are not escaped or validated by `QueryBuilder`; its grammar's
  `wrapTable()` and `wrapColumn()` currently return the provided strings.
- Only `INNER` (default) and the dedicated `LEFT` helper are straightforward
  join patterns; `join()` takes a type string that is inserted into SQL.
- `groupBy()` takes one column at a time and stores only the latest value.
- Empty `whereIn()` input can generate `IN ()`; guard empty lists in calling
  code.
- `distinct()` and the supported predicate surface are intentionally smaller
  than a full ORM/query language.
- `distinct()` may duplicate columns when used with multiple selected columns;
  inspect the generated SQL in that case.
- Aggregates and pagination should be checked against the SQL dialect in use.

### Builder-based schema statements

The SQL builder also exposes direct schema methods in addition to Blueprint:

```php
$query = new QueryBuilder();

$query->createTable('audit_log', [
    'id INTEGER PRIMARY KEY',
    'message TEXT NOT NULL',
])->execute();

$query->alterTable('audit_log')
    ->addColumn('created_at', 'TIMESTAMP')
    ->execute();
```

Public schema helpers are `createTable($table, $columns, $options = [])`,
`alterTable($table)`, `addColumn($column, $definition)`,
`dropColumn($column)`, `modifyColumn($column, $definition)`,
`addIndex($indexName, $columns, $type = '')`,
`dropIndex($indexName)`, `renameColumn($oldName, $newName)`,
`dropTable($table)`, `dropTableIfExists($table)`,
`createTableWithBlueprint($table, $callback)`,
`alterTableWithBlueprint($table, $callback)`,
`compileSelect()`, `compileCreateTable()`, `getGrammar()`, and
`getBindings()`.

These are low-level SQL generation helpers. Definitions are inserted into SQL
directly and must be trusted, dialect-correct SQL. `modifyColumn()` and
`renameColumn()` are recorded by the builder but are not handled by its current
`compileAlterTable()` implementation. Despite its name,
`dropTableIfExists()` currently compiles a plain `DROP TABLE`.

## MongoQueryBuilder

`Mlangeni\Machinjiri\Core\Database\Builders\MongoQueryBuilder` offers a small
fluent API over a MongoDB collection. It requires a `MongoAdapter` or adapter
configuration array and the PHP MongoDB libraries.

```php
use Mlangeni\Machinjiri\Core\Database\Builders\MongoQueryBuilder;

$query = new MongoQueryBuilder('users', [
    'host' => '127.0.0.1',
    'port' => 27017,
    'database' => 'app',
]);

$users = $query
    ->select(['name', 'email'])
    ->where('active', '=', true)
    ->orderBy('name')
    ->limit(20)
    ->get();
```

The constructor is:

```php
new MongoQueryBuilder(
    string $collection,
    MongoAdapter|array|null $adapterOrConfig = null,
    ?string $database = null
);
```

Despite the nullable default in the signature, construction without an adapter
or config array throws. Available methods include `select`, `where`,
`orWhere`, `whereIn`, `whereNull`, `orderBy`, `limit`, `offset`, `insert`,
`update`, `delete`, `get`, `first`, `execute`, `count`, `whereDateRange`,
`whereCurrentWeek`, `whereCurrentMonth`, `whereCurrentYear`, and
`getBindings`.

```php
$created = (new MongoQueryBuilder('users', $mongoConfig))
    ->insert(['name' => 'Ada', 'active' => true])
    ->execute();
// ['insertedId' => '...', 'rowCount' => 1]

$changed = (new MongoQueryBuilder('users', $mongoConfig))
    ->where('active', '=', false)
    ->update(['active' => true])
    ->execute();
// matched, modified, and rowCount

$removed = (new MongoQueryBuilder('users', $mongoConfig))
    ->where('active', '=', false)
    ->delete()
    ->execute();
// deleted and rowCount
```

`update()` updates every document matching the filter, and `delete()` deletes
every matching document. Add a restrictive filter when changing or deleting
data. `get()` returns documents as arrays and normalizes MongoDB ObjectIds to
strings. `first()` applies a limit of one. As with the SQL builder, builder
state is reset after execution.

The Mongo builder's supported operators and date handling are limited; inspect
the filter compiler for advanced MongoDB expressions. It is separate from the
`DatabaseConnection::executeQuery()` PDO path.

## Schema builder and Blueprint

`Mlangeni\Machinjiri\Core\Database\Schema\Blueprint` describes table creation
and alteration using `ColumnBuilder` objects. The simplest entry point is the
SQL builder helper:

```php
use Mlangeni\Machinjiri\Core\Database\Schema\Blueprint;
use Mlangeni\Machinjiri\Core\Database\Builders\QueryBuilder;

$schema = new QueryBuilder();
$schema->createTableWithBlueprint('users', function (Blueprint $table): void {
    $table->id();
    $table->string('name', 120)->notNull();
    $table->string('email')->notNull()->unique();
    $table->timestamps();
});
```

The helper creates the blueprint, calls the closure, then calls `build()` to
execute the operation. For direct use, a blueprint needs a query builder:

```php
$query = new QueryBuilder();
$table = new Blueprint('users', $query);
$table->id();
$table->string('name')->notNull();
$table->build();
```

### Creating, altering, and dropping

```php
$schema->alterTableWithBlueprint('users', function (Blueprint $table): void {
    $table->string('nickname')->nullable();
    $table->dropColumn('legacy_name');
});
```

To drop a table:

```php
$table = new Blueprint('temporary_records', $schema);
$table->setAction('drop')->build();
```

Blueprint exposes table options and operations including:

- Table options: `ifNotExists()`, `temporary()`, `comment()`, `engine()`,
  `charset()`, `collation()`, `autoIncrement()`.
- Key and index definitions: `primary()`, `unique()`, `index()`, `fullText()`,
  `spatialIndex()`, `foreign()`.
- Alter operations: `dropColumn()`, `renameColumn()`, `dropPrimary()`,
  `dropUnique()`, `dropIndex()`, `dropForeign()`, `dropTimestamps()`,
  `dropSoftDeletes()`.
- Convenience columns: `timestamps()`, `softDeletes()`, `auditColumns()`,
  `slug()`, `morphs()`, `rememberToken()`, `ipAddress()`, `userAgent()`,
  `currencyAmount()`, and `percentage()`.
- `getQuery()`, `getTable()`, `hasTimestamps()`, and `hasSoftDeletes()` expose
  blueprint metadata.

Column methods return a `ColumnBuilder`, so chain modifiers on the column
definition before `build()`.

### Blueprint column types

The implemented column helpers include:

| Helper | Notes |
| --- | --- |
| `id($name = 'id')` | Auto-increment primary key |
| `uuid($name = 'uuid')` | String primary key (36 characters) |
| `string($name, $length = 255)` | Variable-length string |
| `text($name)`, `longText($name)` | Text; `longText` currently maps to text |
| `integer($name, $length = 11)` | Integer; the length argument is currently not applied by Blueprint |
| `tinyInteger($name)`, `bigInteger($name)` | Currently use the integer helper |
| `unsignedInteger($name)`, `unsignedBigInteger($name)` | Integer with `UNSIGNED` modifier |
| `foreignId($name)`, `foreignIdFor($name, $relatedTable)` | Unsigned integer foreign identifier |
| `boolean($name)` | Small integer representation |
| `float($name, $precision = 8, $scale = 2)` | Floating-point column |
| `decimal($name, $precision = 10, $scale = 2)` | Fixed-precision numeric column |
| `date($name)`, `dateTime($name)`, `timestamp($name)` | Date/time types |
| `timestampTz($name)` | Currently delegates to `timestamp()` |
| `json($name)`, `jsonb($name)` | Currently map to text |

Additional public helpers `enum()`, `set()`, `binary()`, and `point()` are
present but should be treated as experimental: the current implementation
constructs `ColumnBuilder` through an incorrect namespace, and their driver
support is not portable.

### Constraints and indexes

```php
$schema->createTableWithBlueprint('posts', function (Blueprint $table): void {
    $table->id();
    $table->foreignId('user_id');
    $table->string('slug')->notNull();

    $table->unique('slug');
    $table->index(['user_id', 'created_at'], 'posts_user_created_idx');
    $table->foreign(
        'user_id',
        name: 'posts_user_id_fk',
        references: 'id',
        on: 'users',
        onDelete: 'CASCADE'
    );
});
```

`foreignIdFor($name, $relatedTable)` creates an integer column and records a
foreign-key reference to `id` on the related table. `foreign()` supports an
explicit constraint name, referenced column/table, and delete/update actions.
Automatic naming and actual constraint syntax depend on the implementation
and database dialect; test migrations against the target database.

### Important schema limitations

- The current `buildAlterTable()` executes added and dropped columns, but
  modified columns, rename operations, key/index changes, and foreign-key
  changes are not emitted as separate statements.
- `ifNotExists()`, `temporary()`, and `comment()` are stored by the blueprint
  but are not applied by the current create-table execution path. The current
  grammar already generates `CREATE TABLE IF NOT EXISTS`.
- `dropIfExists` is supported as an internal action but handles failure by
  catching exceptions. The helper is not a robust substitute for a
  dialect-aware `DROP TABLE IF EXISTS`.
- Table and column identifiers, index definitions, comments, and several
  constraint values are interpolated into SQL. Only use trusted schema
  definitions, never request data.

## Column definitions

`Mlangeni\Machinjiri\Core\Database\Builders\ColumnBuilder` is returned by
Blueprint column methods and the query builder's column helpers. Modifiers
include:

```php
$table->string('email')->notNull()->unique();
$table->string('display_name')->nullable()->default('Anonymous');
$table->integer('account_id')->unsigned()->reference('accounts', 'id');
$table->id()->autoIncrement()->primaryKey();
```

Available modifiers are `nullable()`, `notNull()`, `default($value)`,
`unique()`, `unsigned()`, `primaryKey()`, `autoIncrement()`,
`reference($table, $column)`, `foreignKey($references, $on = 'id',
$onDelete = 'RESTRICT', $onUpdate = 'RESTRICT')`, and `comment($text)`.
String defaults are quoted directly; do not pass untrusted values. The special
string `CURRENT_TIMESTAMP` is emitted as an SQL expression.

QueryBuilder also exposes individual column helpers (`id`, `text`, `boolean`,
`float`, `decimal`, `date`, `dateTime`, `timestamp`, `foreignId`, `integer`,
and `string`) for manually assembled column definitions. For complete table
operations, prefer Blueprint.

## Migrations

The migration subsystem consists of `MigrationCreator` and
`MigrationHandler`, registered by `DatabaseServiceProvider` as
`db.migration.creator` and `db.migration.handler`. Migration files live under
`database/migrations/`; the directory must exist.

Create a migration through the registered creator. The migration name becomes
the table name passed to the Blueprint, so use the table name (for example
`users`) rather than a descriptive prefix such as `create_users`:

```php
$creator = $app->resolve('db.migration.creator');
$path = $creator->create('users', true);
```

The optional second argument requests a Blueprint-style stub. A generated
migration has `up(Blueprint $blueprint)` and `down(Blueprint $blueprint)`:

```php
use Mlangeni\Machinjiri\Core\Database\Schema\Blueprint;

class Users
{
    public function up(Blueprint $blueprint): void
    {
        $blueprint->id();
        $blueprint->string('name')->notNull();
        $blueprint->string('email')->notNull()->unique();
        $blueprint->timestamps();
        $blueprint->build();
    }

    public function down(Blueprint $blueprint): void
    {
        $blueprint->setAction('drop')->build();
    }
}
```

The handler uses sorted PHP migration filenames, records applied filenames and
batch numbers in a `migrations` table, and offers:

```php
$handler = $app->resolve('db.migration.handler');
$handler->migrate();       // apply pending files
$ran = $handler->getRanMigrations();
$all = $handler->getRanMigrations(true); // include batch/metadata columns
$handler->rollback();      // reverse the latest batch
$handler->migrateFiles($files); // explicitly run the given filenames
```

`rollback()` reverses the most recent batch, in descending filename order.
`migrateFiles()` runs the supplied files without checking whether each was
already recorded; use it carefully. Migration execution is not wrapped in an
automatic transaction, so each migration should be designed to recover from
partial failure.

`MigrationCreator` also has `getMigrationFiles()`, `getFileName($filename)`,
and `removeMigration($name)`. `removeMigration()` deletes a file; keep generated
migrations in source control and use this operation only when intentionally
removing a migration file.

> [!WARNING]
> The current migration filename-to-class mapping expects a timestamp prefix
> with four underscore-separated parts, followed by the name. Keep the
> generated filename convention. Schema operations have the Blueprint
> limitations noted above, and migrations should be verified on each supported
> database driver.

## Query caching and prefetch

The database directory includes `CachedQueryBuilder` and `PrefetchManager`.
Both integrate with the framework's `CacheManager`; they are distinct:

- `CachedQueryBuilder` decorates a SQL `QueryBuilder` and is intended to cache
  terminal read results, use a configurable TTL and tags, consult cache
  strategies, record cache metrics, and invalidate table tags after writes.
- `PrefetchManager` manages named warmers and can execute query lists or
  normalized SQL extracted from a log.

### CachedQueryBuilder

The decorator takes an existing builder and a cache manager:

```php
use Mlangeni\Machinjiri\Core\Database\Builders\QueryBuilder;
use Mlangeni\Machinjiri\Core\Database\Caching\CachedQueryBuilder;

$cached = new CachedQueryBuilder(
    QueryBuilder::builder('users'),
    $cacheManager
);

$users = $cached
    ->withCache(300, ['users'])
    ->where('active', '=', true)
    ->orderBy('name')
    ->get();
```

Cache controls are `withCache(?int $ttl = null, array $tags = [])`,
`withoutCache()`, and `withStrategy(string $strategy)`. `getBuilder()` returns
the wrapped query builder. The wrapper's dynamic method forwarding is intended
to cache `get`, `first`, `count`, `sum`, `avg`, `min`, and `max`.

> [!WARNING]
> The cache decorator is not currently a reliable drop-in for all builder
> operations. Its write invalidation path calls `toSql()`, which is not
> implemented by the SQL `QueryBuilder`; its declared write methods also
> include operations the builder does not provide. Read-cache integration
> relies on cache tagging and `remember()` behavior from the configured
> `CacheManager`. Verify these APIs and hit/miss behavior with your selected
> cache backend, and do not use the decorator for writes until the invalidation
> path is fixed.

### PrefetchManager and application boot

The database service provider checks `DB_PREFETCH` during boot. When enabled,
it loads `database/cache-prefetch-db.php`, expects that file to return an array
of callbacks, and invokes each callback with a `PrefetchManager`. A
`CacheManager` must be registered in the application.

```php
use Mlangeni\Machinjiri\Core\Database\Caching\PrefetchManager;

return [
    'users' => static function (PrefetchManager $manager): void {
        $manager->registerWarmer('active-users', static function ($cache): void {
            // Put application-specific, safe cache-warming logic here.
        });

        $manager->warm('active-users');
    },
];
```

`PrefetchManager` provides `registerWarmer($name, $callback)`, `warm($name)`,
`warmAll()`, `warmFromLog($logFile, $limit = 1000, $queryExecutor = null)`,
and `warmFromArray($queries, $queryExecutor = null)`. Pass an explicit
`queryExecutor` to the latter two methods; their default references
`DatabaseConnection\DB::select()`, which is not the documented
`DatabaseConnection` API.

Use only a trusted query list or a read-only SELECT log for prefetch. Log
parsing is heuristic, and the log helper recognizes INSERT, UPDATE, and DELETE
as well as SELECT; it can execute write statements if supplied such input.
Query normalization is not a parameterization or SQL-safety mechanism. The
prefetch utilities currently cache under `dbq:` keys for one hour.

## Seeders

Seeders are PHP classes extending
`Mlangeni\Machinjiri\Core\Database\Seeder\Seeder`. Implement `run()`:

```php
namespace Mlangeni\Machinjiri\Database\Seeders;

use Mlangeni\Machinjiri\Core\Database\Seeder\Seeder;

class UsersSeeder extends Seeder
{
    public function run(): void
    {
        $this->table('users')
            ->insert([
                'name' => 'Ada Lovelace',
                'email' => 'ada@example.com',
            ])
            ->execute();
    }
}
```

Seeder helpers include:

- `$this->table($name)` returns an SQL `QueryBuilder`.
- `$this->query($sql)` executes raw SQL with no parameter argument.
- `$this->call($seederOrArray)` invokes other seeder classes.
- `$this->count($table)` counts records.
- `$this->seedWithTransaction($callback)` runs a callback in a transaction.
- `$this->disableForeignKeyConstraints()` and
  `$this->enableForeignKeyConstraints()` provide MySQL and SQLite toggles.

`SeederManager` supports creating files with `make($name, $overwrite = false)`,
running a seeder with `run($name)`, running the directory with `runAll()`,
running all seeders transactionally with `runAllInTransaction()`, refreshing
selected tables and seeders with `refresh($tables, $seeders)`, listing files
with `list()`, bulk creation with `makeMultiple()`, and run statistics with
`getStatistics()`. Seeders are located under `database/seeders/`.

> [!WARNING]
> Seeder generation, filename parsing, class-name resolution, and transaction
> failure handling have implementation limitations. Confirm the generated
> class can be loaded and run in the target application before relying on
> manager automation. `refresh()` truncates or deletes data and should only be
> used against an intentional development/test database.

## Factories and sample data

Two factory styles exist:

1. `Database\Factory\Factory` stores static Faker definitions, states, and
   callbacks for array-shaped records.
2. `Database\Factory\FactoryManager` generates factory files in
   `database/factories/` and runs classes implementing the factory contract.

The static style:

```php
use Mlangeni\Machinjiri\Core\Database\Factory\Factory;

Factory::define('User', static function ($faker): array {
    return [
        'name' => $faker->name(),
        'email' => $faker->unique()->safeEmail(),
    ];
});

$unsaved = Factory::make('User');
$manyUnsaved = Factory::factoryForModel('User')
    ->count(5)
    ->attributes(['active' => true])
    ->make();
```

Definitions receive a Faker generator. Static factory APIs include `faker()`,
`define()`, `state()`, `afterMaking()`, `afterCreating()`,
`factoryForModel()`, `make()`, `create()`, `raw()`, and `rawMany()`.
`ModelFactory` provides `count()`, `attributes()`, `state()`, `make()`, and
`create()`.

To use the file-based manager, resolve it from the application:

```php
$factories = $app->resolve('db.factory.manager');
$file = $factories->make('User');
$fakeRows = $factories->fake('User', 5);
$result = $factories->run('User', 5);
```

Generated factory classes define `definition(): array` and may provide
`getTableName()` or `migration()` methods. `FactoryManager` also supports
`makeMultiple()`, `runMultiple()`, `migrate()`, `list()`, `getStatistics()`,
`getFaker()`, and `registerAutoload()`.

The manager requires FakerPHP. Add it as an application dependency before
using factory features; it is not guaranteed by the framework's database
connection support alone.

> [!WARNING]
> The static `Factory::create()` persistence path currently attempts a second
> execution to obtain the inserted ID after the insert has already reset the
> query builder. Do not rely on its returned ID. The file-based manager has
> separate behavior and should also be tested with your database. Factory
> definitions must match the target table schema.

`FactoryBuilder::defineCommonFactories()`,
`FactoryBuilder::defineCommonStates()`, and
`FactoryBuilder::seedCommonData()` offer example `User`, `Post`, and
`Category` definitions, but are sample conveniences rather than an automatic
schema or a universal seed plan.

## Grammars

The grammar classes compile parts of schema SQL and expose the following
operations:

- `Grammar`: `setTablePrefix()`, `wrapTable()`, `wrapColumn()`,
  `compileCreateTable()`, `compileAlterTable()`, `compileDropTable()`,
  `compileTruncateTable()`, `compileAutoIncrement()`, and
  `compileColumnType()`.
- `MySqlGrammar`: MySQL integer/string/numeric type mapping and MySQL
  `AUTO_INCREMENT`.
- `PostgresGrammar`: PostgreSQL type mapping and sequence-style auto increment.
- `SQLiteGrammar`: SQLite type mapping and SQLite autoincrement behavior.

`DatabaseConnection::getGrammar()` selects `PostgresGrammar` for `pgsql`, and
`MySqlGrammar` for every other driver. Consequently SQLite schema operations
that instantiate a builder through the static connection API currently
receive the MySQL grammar; treat SQLite DDL generation as limited and verify
generated SQL before use. `QueryBuilder::getGrammar()` returns the grammar
already attached to that builder.

Grammars are SQL compilation helpers, not an identifier-sanitization layer or
a full cross-database compatibility system. Generated SQL and constraints
must be tested against the actual database server.
