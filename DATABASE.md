# Database Support Plan

Planning document for using databases other than DBF from Nantucket. The
first targets are **SQLite**, **PostgreSQL** and **Microsoft SQL Server
(MSSQL)**, behind a driver layer that makes later ones easier to add.

Status: **proposal, nothing here is implemented.** New syntax and names are
suggestions. Choices that need an answer are in
[Decisions needed](#11-decisions-needed), and the rest of the document
assumes the recommended answer to each.

## Contents

1. [Summary](#1-summary)
2. [Where the code is today](#2-where-the-code-is-today)
3. [Architecture](#3-architecture)
4. [Connecting and choosing a database](#4-connecting-and-choosing-a-database)
5. [How xBase ideas map to SQL](#5-how-xbase-ideas-map-to-sql)
6. [Commands that are not valid](#6-commands-that-are-not-valid)
7. [Command review](#7-command-review)
8. [Function review](#8-function-review)
9. [Data types](#9-data-types)
10. [Phases](#10-phases)
11. [Decisions needed](#11-decisions-needed)
12. [Risks](#12-risks)
13. [Adding another database later](#13-adding-another-database-later)

---

## 1. Summary

- **Most commands can work.** Navigation, `REPLACE`, `LIST`, `BROWSE`,
  `COUNT`, `SUM`, `REPORT FORM`, relations and filters all run through one
  work area type, so most of the work is beneath the commands rather than
  in them.
- **Five commands are never valid on a SQL table** in the first version:
  `PACK`, `RECALL`, `REINDEX`, `MODIFY STRUCTURE` and `INDEX ON ... UNIQUE`.
  They raise "Not valid for current database". A few others are refused only
  in some forms ([section 6](#6-commands-that-are-not-valid)).
- **The hard part is the record model, not the SQL.** SQL tables have no
  record numbers, no deleted flag, no blank records and no fixed row order.
  [Section 5](#5-how-xbase-ideas-map-to-sql) says how each is handled.
- **DBF behaviour must not change.** The current code becomes the first
  driver, and the existing tests guard it.
- **Order of work:** make errors safe, extract the driver layer, then SQLite
  (no server needed), PostgreSQL and MSSQL.

## 2. Where the code is today

A command goes through three layers:

```
std.ch rule            REPLACE x WITH y FOR z   =>  DBEval( {|| _FIELD->x := y}, {|| z}, ... )
built-in function      internal/vm/bi_db.go, internal/dbcmd, internal/screens, internal/forms
work area              internal/db: WorkArea -> *Table (DBF), []*Index (NTX), *Memo (DBT/FPT)
```

The good news is that scoped commands share one loop (`eachRecord` in
`internal/vm/bi_db.go`), and feature packages already register themselves
with the core, which is the pattern a driver should follow.

What stands in the way:

| Finding | Where | Consequence |
|---|---|---|
| `WorkArea.T` is a concrete `*Table`, used directly outside the package | about 140 lines, mostly `bi_db.go`, `dbcmd.go` and `screens/ui.go` | Needs an interface before anything else |
| `WorkArea` mixes xBase rules (filter, deleted, relations) with NTX upkeep and byte buffers | `internal/db/workarea.go` | Has to be split in two |
| **Read errors are ignored while moving**: `stepFwd`, `stepBack` and `Seek` drop the result of `load()` | `internal/db/workarea.go` | On a lost connection a scan would carry on with the previous row's data |
| **Write errors are ignored**: about 55 unchecked calls to `Append`, `PutField`, `Commit`, `Skip` and so on | `screens/ui.go` (40), `dbcmd.go` (16) | A constraint failure in `BROWSE` would look like a successful save |
| The `VIA` clause is parsed but ignored | `std.ch`, `DBUSEAREA` | `USE t VIA "NOSUCHDRIVER"` opens the DBF without complaint |
| `VIA SQLITE` (no quotes) fails with "Variable does not exist" | `std.ch` uses `<rdd>`, not `<(rdd)>` | Rule needs changing |
| Table names are treated as file paths | `FindFile`, `aliasFromPath`, status bar, debugger | `sales.orders` would be read as file `sales` with extension `.orders` |
| `SDF` export copies raw bytes from the record buffer | `dbcmd.go`, `__DBCOPY` | Must format from values |
| `CREATE FROM` and `MODIFY STRUCTURE` loop `1` to `RecCount()` | `dbcmd.go`, `screens/ui.go` | Must scan instead, as SQL keys have gaps |
| The status bar reads the record count on every clock tick | `screens/status.go` | Would run `COUNT(*)` repeatedly on the server |

The first three matter most. They are close to harmless on a local file, but
not over a network, so they come first in the [phases](#10-phases).

**Test baseline.** `go test ./...` already fails on macOS, in two groups:
shared-lock tests (macOS locks belong to the process, a limit noted in
DOCUMENTATION.md) and debugger tests (a program is found as `CALC.prg` where
the tests expect `calc.prg`). Neither comes from this work, but use Linux CI
as the reference, or fix these first so regressions are visible.

## 3. Architecture

### Layers

```
commands and functions        ask for a capability, then use the work area
        |
WorkArea (shared)             alias, filter, relations, Found/EOF/BOF, scopes, LOCATE
        |
Cursor (interface)            move, seek, read, write, lock, orders
        |
   +----+-------------------------+
DBF driver                    SQL cursor (shared by all SQL databases)
(today's code)                    |
                              Dialect (interface)
                              SQLite | PostgreSQL | MSSQL
```

There are two interfaces because there are two kinds of extension:

- A **Driver** is a new kind of data source. A CSV driver would be one.
- A **Dialect** is a small description of one SQL database. MySQL would need
  only this.

### Proposed packages

```
internal/db             WorkArea, FieldDef, errors, the interfaces, driver registry
internal/db/dbf         DBF, NTX, memo, code pages, file locks (moved, not rewritten)
internal/db/sqldb       SQL cursor, expression translator, connections
internal/db/sqldb/sqlite, postgres, mssql      dialects
```

Drivers register in `init()` and `internal/features` links them in, as it
does for the other feature packages. `internal/vm` never imports a driver.

### Interfaces (sketch)

```go
// Driver opens tables of one kind of data source.
type Driver interface {
    Name() string                       // "DBF", "SQLITE", ...
    Connect(ctx context.Context, spec ConnSpec) (Conn, error)
}

// Conn is a database: a directory for DBF, a connection for SQL.
type Conn interface {
    Driver() Driver
    Caps() Caps
    Open(ctx context.Context, table string, o OpenOptions) (Cursor, error)
    Create(ctx context.Context, table string, fields []FieldDef) error
    Tables(ctx context.Context) ([]TableInfo, error)
    Close() error
}

// Cursor is one open table. It knows nothing of filters or relations.
type Cursor interface {
    Fields() []FieldDef
    DisplayName() string                // replaces filepath.Base(T.Path)
    Caps() Caps

    First(ctx context.Context) error
    Last(ctx context.Context) error
    Step(ctx context.Context, dir int) error
    GoTo(ctx context.Context, id value.Value) error
    Seek(ctx context.Context, key value.Value, o SeekOptions) (bool, error)
    RecID() value.Value                 // number or string
    AtEnd() bool
    Count(ctx context.Context) (int64, error)

    Get(field int) (value.Value, error)
    Put(field int, v value.Value) error
    Append() error                      // starts a new row; Commit writes it
    Delete(ctx context.Context) error
    Commit(ctx context.Context) error

    Orders() OrderSet                   // INDEX ON, SET ORDER, ...
    Locks() Locker
    Close() error
}
```

Everything that can touch a server takes a context and returns an error.
The context lets Ctrl-C cancel a slow query; today the interrupt flag is
only checked between instructions and records.

Optional features are separate small interfaces a cursor may also implement,
so a simple driver can leave them out:

| Interface | Used for |
|---|---|
| `Packer`, `Recaller` | `PACK`, `RECALL` (DBF only) |
| `Restructurer` | `MODIFY STRUCTURE` |
| `Zapper` | `ZAP` |
| `Counter`, `Summer` | `COUNT` and `SUM` done by the server |
| `ScopeScanner` | Passing a filter or `FOR` condition to the server |
| `Transactor` (on `Conn`) | `BEGIN TRANSACTION` |

When one of the speed-ups (`Counter`, `Summer`, `ScopeScanner`) is missing,
the command falls back to today's record-by-record loop. A new driver is
therefore correct first and fast later.

### Capabilities

`Caps` is a set of flags, with one check beside the existing `needWA`:

```go
wa := vm.needCap(db.CapPack, "PACK")    // raises if no table, or not valid
```

No command should ever test for a database by name (`if driver == "MSSQL"`).
If one seems to need that, a capability is missing.

### SQL dialect

```go
type Dialect interface {
    Name() string
    Quote(ident string) string          // "name" or [name]
    Placeholder(n int) string           // ?, $1, @p1
    Limit(query string, n int) string   // LIMIT n, or OFFSET ... FETCH / TOP
    KeysetAfter(cols []OrderCol) string // "rows after this one"
    ByteOrder(expr string) string       // collation that sorts like xBase
    Columns(ctx context.Context, q Queryer, table string) ([]Column, error)
    PrimaryKey(ctx context.Context, q Queryer, table string) ([]string, error)
    FromColumn(c Column) FieldDef
    ToColumn(f FieldDef) (string, error)
    InsertReturningKey(...) string      // RETURNING, or OUTPUT INSERTED
    Function(name string, args []string) (string, bool)
    Locker(conn *sql.Conn) Locker
    Classify(err error) error           // to db.ErrLocked, ErrDuplicate, ErrConnLost ...
}
```

Rules for all generated SQL: values are always parameters, and identifiers
are always quoted and must come from the table's own column list.

### Go drivers

| Database | Module (checked 24 December 2026) | Licence |
|---|---|---|
| SQLite | `modernc.org/sqlite` v1.64.0 | BSD |
| PostgreSQL | `github.com/jackc/pgx/v5` v5.13.0 | MIT |
| MSSQL | `github.com/microsoft/go-mssqldb` v1.12.0 | BSD |

Checked for this plan:

- All three build with `CGO_ENABLED=0`, as `make dist` requires, for every
  system CI covers (Linux, macOS, Windows, FreeBSD).
- The stripped macOS binary grows from **6.5 MB to 13.3 MB** with all three.
  Alone, SQLite gives 10.3 MB, PostgreSQL 9.6 MB and MSSQL 7.7 MB. Programs
  packaged with `nantucket build` grow by the same amount.
- `licenses_test.go` will need **19 more modules** in `NOTICE` and
  `THIRD_PARTY_LICENSES`.

Build tags (`nosqlite`, `nopostgres`, `nomssql`) could offer a small build.

## 4. Connecting and choosing a database

**For review before building starts.** Points that need a yes or no are listed
under [To confirm](#to-confirm).

### The idea

- A **connection** is an open database with a short name, such as `shop`.
- One of them is the **current database**. `USE` and `CREATE` look there.
- DBF files are always available, under the reserved name `DBF`, and are
  current when Nantucket starts. **Programs that never use `CONNECT` behave
  exactly as they do now.**

### A typical program

```
CONNECT TO "shop.db" AS shop        && opens the database, makes it current

USE customers ORDER BY name
BROWSE

USE orders NEW                      && also from shop
USE rates IN DBF NEW                && rates.dbf, while shop stays current

DISCONNECT shop                     && closes customers and orders, not rates
```

### Commands

```
CONNECT TO <database> [VIA <driver>] [AS <name>] [READONLY | CREATE]
CONNECT TO ENV <variable> [VIA <driver>] [AS <name>] [READONLY]
SET DATABASE TO [<name>]
DISCONNECT [<name> | ALL]
USE <table> [IN <name>] ...
```

**CONNECT** opens a database and makes it current.

| Database | `<database>` | `VIA` |
|---|---|---|
| SQLite | A file: `"shop.db"` | `SQLITE` |
| PostgreSQL | `"postgres://user@server/sales"` | `POSTGRES` |
| MSSQL | `"sqlserver://server?database=stock"` | `MSSQL` |

- `VIA` is only needed when the text doesn't show the type. `postgres://`,
  `sqlserver://`, `.db`, `.sqlite` and `.sqlite3` are recognised.
- Without `AS`, the name is the file or database name: `shop`, `sales`. Names
  ignore case. A name already in use, or `DBF`, is an error.
- SQLite files are found as other files are, using `SET DEFAULT` and
  `SET PATH`. **A missing file is an error**, so a typing mistake can't create
  an empty database. Creating one is explicit: `CONNECT TO "shop.db" CREATE`.
- `READONLY` refuses every change through that connection.
- If it fails, an error is raised and the current database doesn't change.

**SET DATABASE TO** changes the current database. With no name, or `DBF`, it
goes back to DBF files. Open tables and the selected work area aren't affected.

**DISCONNECT** saves pending changes, closes that connection's tables, then
closes the connection. With no name it closes the current one. If it was
current, DBF becomes current. An open transaction is an error: the program must
commit or roll back first.

**QUIT**, or the end of the program, saves pending changes and disconnects, as
it closes tables now. An unfinished transaction is rolled back.

### Which database a command uses

| Command | Uses |
|---|---|
| `USE`, `CREATE`, `dbCreate()`, `DIR` with no argument | The current database, or `IN <name>` |
| Commands on an open table (`LIST`, `REPLACE`, `PACK`...) | **The table's own database**, whatever is current |
| `BEGIN`, `COMMIT`, `ROLLBACK TRANSACTION`, `SqlExec()`, `SqlQuery()` | The current database |
| `COPY TO`, `SORT TO`, `TOTAL ON`, `COPY STRUCTURE TO` | DBF, or `IN <name>` |
| `APPEND FROM` | A DBF or text file, or `IN <name>` |

So "Not valid for current database" is decided by the table for table commands,
and by the current database for the rest. The message names the database.

Writing to DBF by default makes exporting simple, and means no copy can create
a server table by accident:

```
USE customers IN sales
COPY TO custlist                && custlist.dbf
COPY TO customers IN shop       && a new table in the SQLite database
```

`COPY TO ... IN` to a table that already exists is an error. It never replaces
or adds to it; use `APPEND FROM` to add rows.

### Table names

- `USE sales.orders` opens table `orders` in schema `sales`, alias `ORDERS`.
  With no schema, the database's default is used.
- Names match without regard to case. If two differ only by case, the exact
  one is used, and if neither is exact, it's an error.
- Names with spaces go in quotes: `USE "order lines"`, alias `ORDER_LINES`.
- A path or `.dbf` extension on a SQL table is an error suggesting `IN DBF`.

### Mixing databases

Each work area belongs to one connection, and they can be mixed freely. A
relation from a DBF table into a SQL table works, and so does copying between
databases. A transaction covers one connection only.

### USE ... VIA

`VIA` on `USE` is ignored today. It will accept `"DBF"`, and `"DBFNTX"` for
Clipper programs. Any other driver is an error suggesting `CONNECT`, so there is
one way to connect. For `CONNECT`, the driver can be written with or without
quotes, or as `VIA (cDriver)` for a variable.

### Passwords

- **A password never has to be in the command.** The dot prompt saves lines to
  `~/.nantucket_history`, and `nantucket build` packages the program's source.
- Nantucket looks in this order:
  1. the text given, or the environment variable named by `ENV`
  2. the database's own method: `.pgpass` for PostgreSQL, Windows sign-in for
     MSSQL
  3. a hidden prompt, if there is a keyboard
- `CONNECT` lines containing a password are left out of the history file.
- Passwords are removed from errors, traces and `DISPLAY STATUS`.
- Server connections are encrypted, and the server's certificate checked,
  unless the connection text turns that off.

```
CONNECT TO ENV SHOP_DSN AS shop     && SHOP_DSN holds the whole text
```

### Lost connections

- An error is raised on the command that found it. Nothing is retried silently,
  as a save may or may not have reached the server.
- That connection's tables stay open, but any use of them raises the same
  error until `DISCONNECT` and `CONNECT`.
- Unsaved changes are lost, and the message says so. `DISCONNECT` still works.

### At the dot prompt

- The status bar shows the connection before the table: `shop:CUSTOMERS`. With
  no table open, it shows the current database unless that is DBF.
- `DISPLAY STATUS` lists the connections, marking the current one.
- `DIR` lists the current database's tables and views.

### Functions

| Function | Returns |
|---|---|
| `dbConnect(cDatabase, [cDriver], [cName], [lReadOnly])` | The connection's name, as `CONNECT` |
| `dbDisconnect([cName])` | `NIL`, as `DISCONNECT` |
| `dbDatabase([cName])` | The current database's name, optionally changing it |
| `dbConnections()` | Array of names |

A program can change database and put it back:

```
cOld := dbDatabase( "sales" )
...
dbDatabase( cOld )
```

### Alternatives considered

- **`USE ... VIA ... IN "<connection text>"` with no `CONNECT`.** Every `USE`
  would repeat the details, and transactions would have nothing to belong to.
- **`OPEN DATABASE` and `CLOSE DATABASE`.** `CLOSE DATABASE` already matches
  `CLOSE DATABASES` (all tables) as an abbreviation.
- **A file of saved connections.** Useful, but `ENV` covers the main need. It
  could be added later.

### To confirm

| # | Question | Written above as |
|---|---|---|
| A | Are the words right: `CONNECT TO`, `SET DATABASE TO`, `DISCONNECT`, `IN`? | Yes. FoxPro uses `USE ... IN` for a work area number, but Nantucket doesn't accept that today |
| B | Should `CONNECT` also make the database current? | Yes, saving a line in most programs |
| C | Should a missing SQLite file be an error? | Yes, unless `CREATE` is given |
| D | Should `COPY TO` write a DBF even when a SQL database is current? | Yes, unless `IN` is given |
| E | Should table commands follow the table's database, not the current one? | Yes, or `SET DATABASE` would change what an open table can do |

## 5. How xBase ideas map to SQL

### Record numbers

`RecNo()`, `GO`, `BROWSE` and relations need something that identifies a row.
**On a SQL table that is its primary key**, a number or a string:

```
USE customers
GO 324                  && the customer whose key is 324

USE countries
GO "XYZ"                && the country whose key is XYZ
? RecNo()               && XYZ
```

| Table has | `RecNo()` is | Writable |
|---|---|---|
| A one-column key, whole number or string | The key itself | Yes |
| Any other key (several columns, a date...) | A number given to each row when first seen, valid until the table is closed | Yes |
| No unique key (or a view) | The same | **No, opened read-only** |

A single-column unique key that can't be `NULL` is used when there is no
primary key. There is nothing to set up. To find a row by any other field, use
an order and `SEEK`, or `LOCATE`.

Using the key has a useful effect: `SET RELATION TO cust_id INTO customers`
finds the right customer with no index.

Differences programs will notice:

- **Strings need quotes.** `GO XYZ` already means "go to the number in the
  variable `XYZ`", and programs use `GO nRec` constantly. If there is no such
  variable, the error's hint should suggest `GO "XYZ"`.
- **Numbers have gaps.** `FOR n := 1 TO LastRec()` with `GO n` is wrong on SQL
  tables. Use `DO WHILE !Eof()` with `SKIP`.
- `RecNo()` can be a string, so `Str(RecNo())` fails on such a table.
- `GO` to a missing key goes to `EOF`. The wrong type for the key is an error.
- `RECORD <id>` in a scope and `dbRLock(<id>)` take the same values. `dbGoto()`
  treats a string as 0 today, so `GO "XYZ"` goes to `EOF` on a DBF.

The databases' own row positions aren't used, as they aren't stable:
PostgreSQL's `ctid` changes when a row is updated, MSSQL's `%%physloc%%` is
undocumented, and `VACUUM` can renumber SQLite's `rowid` unless it is the
declared `INTEGER PRIMARY KEY`.

*Possible later addition:* `SET ID TO <field>`, to use another unique field for
`GO` and `RecNo()`. Left out for now, since `SEEK` does the same job. Because
the driver layer accepts either type, it could be added without redesign.

### When queries are sent

Commands that describe what is wanted don't fetch rows. **The first thing that
needs a row does**, with one query covering the order and filter in force.

```
USE customers ORDER BY state, name FOR balance > 100      && all in one

USE customers                                             && or step by step
INDEX ON state + name TO custorder
SET FILTER TO balance > 100
GO TOP

LIST                                                      && first row query
```

Either way, `LIST` sends a query of this form for the first batch:

```sql
SELECT ... FROM customers WHERE balance > 100 ORDER BY state, name, id LIMIT 100
```

- `USE`, `INDEX ON`, `SET INDEX`, `SET ORDER`, `SET FILTER`, `SET RELATION`,
  `GO TOP` and `GO BOTTOM` only record what is wanted.
- Reading a field, `Eof()`, `Bof()`, `RecNo()`, `SKIP`, `SEEK` and the listing
  commands need a row, so they send the query.
- Changing the order or filter discards the current batch.
- `USE` does make a small call, to check the table exists and read its columns
  and key. The answer can be kept for the connection.
- There is no separate "fetch" command. Existing programs wouldn't have it.
- **The status bar must not cause a query.** It is redrawn after each command
  at the dot prompt, so it leaves the record number out until a row is read.
- A failed row query is reported by the command that needed the row, not by
  the `USE` or `SET FILTER` before it.

`ORDER BY` takes a list of fields, each optionally `DESC`. `FOR` is used rather
than `WHERE` to match other commands, and sets the same filter as
`SET FILTER TO`. On DBF, `FOR` works the same way, but `ORDER BY` is not valid
at first, as DBF needs an index file for it.

Joins, grouping and choosing columns are left to `SqlQuery()`.

### Where commands start

SQL tables follow the rules DBF tables have now:

| Command | Starts at |
|---|---|
| `BROWSE`, `EDIT` | Current record |
| `DISPLAY`, `REPLACE`, `DELETE`, with no scope | Current record only |
| Anything with `NEXT n`, `REST` or `WHILE` | Current record onwards |
| `LIST`, `COUNT`, `SUM`, `LOCATE`, `COPY TO`, or anything with only `FOR` or `ALL` | Top |

- `USE` starts at the first record, in order. `INDEX ON` and `SET INDEX TO` go
  back to it; `SET ORDER TO` stays on the same record.
- `BROWSE` shows the current record as its first row, fetching one screenful
  from there. Earlier rows are fetched only on Page Up. On leaving, the
  pointer is on the highlighted row.
- `BROWSE` goes to the top if the pointer is at `EOF` (after a full `LIST`, for
  example) or the filter excludes the current record.
- New for SQL: if another user has deleted the current row, `BROWSE` starts at
  the next row in order.

### Row order and moving

Without an order, rows are sorted by the key. Moving fetches a batch using the
last row's position ("rows after this key"), not `OFFSET`, which slows down as
tables grow and skips rows when others insert.

- Batch size: about 100 rows for a scan, 1 for a single `SKIP` or `SEEK`.
- `SKIP 0`, `RLock()` and starting an edit always read the row again.
- `NULL`s in order columns need care: `(k, id) > (NULL, 2)` matches nothing,
  so a scan would silently stop early. The databases also sort `NULL`s in
  different places. The dialect must treat `NULL` as lowest everywhere.

### Deleted records

SQL rows have no deleted mark, so `DELETE` removes the row.

- After `DELETE` the pointer stays put and `Deleted()` is `.T.` until it
  moves. `SKIP` goes to the next row, so `DELETE ALL FOR ...` and
  `DO WHILE` loops work.
- `RECALL` and `PACK` are not valid, and `SET DELETED` has no effect.

**Confirmation.** A new setting asks before rows are removed. It is ON by
default, and programs can turn it off:

```
SET DELCONFIRM OFF
DELETE FOR balance = 0
SET DELCONFIRM ON
```

- It covers `DELETE`, `dbDelete()`, `ZAP`, and `Ctrl-U` in `BROWSE` and `EDIT`.
- `DELETE FOR ...` asks **once**, with the number of rows: "Delete 37 rows from
  customers?". Today it is a loop calling `dbDelete()`, so it needs its own
  function. A program's own loop calling `DELETE` is asked each time.
- Answering No deletes nothing and leaves the pointer where it was.
- **With no keyboard** (`-stream`, scripts), it raises an error suggesting
  `SET DELCONFIRM OFF`. `Alert()` would answer No by itself there, and the
  program would carry on as if the rows had gone.
- It has no effect on DBF tables, or on `SqlExec()`.
- `SET CONFIRM` and `SET SAFETY` already have other meanings. The name avoids
  starting with `DELE`, which is the short form of `SET DELETED`.

### Adding records

`APPEND BLANK` can't insert a blank row, since required columns, unique keys
and foreign keys would reject it. Instead it starts a new row in memory and
the `INSERT` happens when the row is saved: on moving, `COMMIT`, `UNLOCK` or
close.

- Columns the program didn't set are left out, so database defaults apply.
- `RecNo()` is 0 until the row is saved, and then its new key.
- **An error such as a duplicate key appears at the save**, perhaps on a
  `SKIP`, not on the `REPLACE` that caused it. The message must name the table.

### Changing records

- Only changed columns are written.
- The `UPDATE` also checks that those columns still hold the values that were
  read. If not, it raises "Record was changed by another user" instead of
  overwriting. This works without locks.
- Each saved row is its own transaction unless one is open.

### Orders and indexes

NTX files hold positions in a DBF, so they can't be used. An order becomes a
sort:

| Command | On a SQL table |
|---|---|
| `INDEX ON <key> TO <name>` | Defines an order **for this session**. Doesn't change the database |
| `SET INDEX TO <name>` | Uses a session order, or an existing database index of that name |
| `SET ORDER TO <n>` | Chooses among them. 0 is key order |
| `SEEK`, `FIND` | A query on the order's key |

xBase programs run `INDEX ON` freely to make temporary files. Turning that
into `CREATE INDEX` on a shared server would be slow, often forbidden, and a
surprise to its owner. Permanent indexes can be made with `SqlExec()`.

The key must be translatable: fields, `+`, `Upper()`, `Lower()`, `DToS()`,
`Str()`, `SubStr()`, `Left()` and similar. Otherwise the command raises "not
valid", with a hint naming the part that can't be translated.

**Sort order.** xBase compares bytes. PostgreSQL often sorts by language rules
and MSSQL usually ignores case, so `SEEK "Jo"` followed by
`DO WHILE name = "Jo"` could miss rows. Text orders therefore ask for byte
order (`COLLATE "C"`, `Latin1_General_BIN2`, SQLite's default). The cost is
that existing text indexes with another collation won't be used.

### Conditions (FOR, WHILE, SET FILTER)

Conditions are compiled code blocks, which can't be sent to a server. Blocks
keep their source text and captured variable names, though, so a translator
can parse the text again and turn the simple ones into `WHERE`.

The safe rule: **the server may return too many rows, never too few, and
Nantucket always checks the original condition again.** A partial or cautious
translation is then still correct.

Traps to cover in tests:

- `name = "Jo"` with `SET EXACT OFF` means "starts with". `LIKE 'Jo%'` won't
  do on SQLite, where it also matches `JONES`.
- `"Ann" = "Ann  "` is true on MSSQL and false on SQLite.
- `NEXT n` counts rows **before** `FOR` is tested, and `WHILE` stops at the
  first failure. With either, the `FOR` condition can't be sent.
- A variable in the condition may change during the scan.
- `!(x = 5)` is true for a blank in xBase and unknown for a SQL `NULL`.

**What is translated first.** Fields compared with values or variables, joined
with `.AND.`, `.OR.` and `.NOT.`, come with the first SQLite release (Phase 2).
Without that, a filter would pull every row across the network. Anything else,
such as a call to the program's own function, is checked by Nantucket row by
row: correct, but slower. More functions are added in Phase 6.

`COUNT` and `SUM` can only be done wholly by the server when the condition
translates **exactly**.

### NULL

- Reading `NULL` gives the blank value for the type, as existing programs
  expect.
- Saving a row doesn't touch columns that weren't changed, so a `NULL` stays.
- `REPLACE x WITH NIL` stores `NULL` (a type error today). `FieldIsNull(n)`
  tests for it.
- A blank date is stored as `NULL`, as SQL has no blank date.

### Character fields

DBF fields are padded to their width: `Len(name)` is 10 for a `C(10)` field,
and programs rely on it. For SQL:

- `char(n)` and `varchar(n)` are padded to `n` when read, and trailing spaces
  are removed when a `varchar` is written.
- Columns with no length (`text`, common in PostgreSQL and SQLite) are
  character fields, not padded, shown 30 wide. Making them memos would show
  just "memo" for most columns in `BROWSE`.
- A value longer than its shown width must never be cut short by an edit.
  SQLite doesn't enforce `varchar(20)`, so this will happen.

### Locks

| | SQLite | PostgreSQL | MSSQL |
|---|---|---|---|
| `RLock()`, `dbRLock()` | Lock file beside the database, using today's byte-range locks | Advisory lock | `sp_getapplock` |
| `FLock()` | The same | Advisory lock on the table | `sp_getapplock` on the table |

As with DBF, these are seen only by other Nantucket sessions. Other programs
are covered by the check made when saving. Real row locks were rejected: they
need a transaction held open while a user types, which blocks other programs.

- Locks belong to one connection, so each Nantucket connection keeps a single
  dedicated one rather than using a pool.
- PostgreSQL advisory locks don't work through PgBouncer in transaction mode.
- SQL tables open shared, whatever `SET EXCLUSIVE` says, and changes don't
  *require* a lock. `USE ... EXCLUSIVE` takes the table lock and sets
  `NetErr()` if it can't.

### Transactions (new)

```
BEGIN TRANSACTION
COMMIT TRANSACTION
ROLLBACK TRANSACTION
```

- `COMMIT` alone keeps its meaning: write pending changes.
- These are not valid on DBF, which has nothing to roll back to.
- After a rollback, open tables reread their current row.
- PostgreSQL refuses all work after an error in a transaction, so each save
  inside one uses a savepoint.

## 6. Commands that are not valid

### The message

```
Error POSTGRES/2020  Not valid for current database: PACK
  PACK removes records marked as deleted. PostgreSQL removes them straight away.
```

- It is an ordinary runtime error, so `TRY`, `BEGIN SEQUENCE` and
  `ErrorBlock()` can handle it.
- `e:description` is always `Not valid for current database`, `e:operation`
  is the command and `e:subsystem` is the driver.
- `e:genCode` is a new `EG_UNSUPPORTED` (30, Clipper's value), to be added to
  `error.ch`. The sub-code 2020 is a suggestion.
- The second line is the existing `Hint` and should say what to do instead.
- The check comes **before** anything happens: no half-done work, no
  overwritten files, no designer opened and then refused.

### The list

| Command | DBF | SQLite | PostgreSQL | MSSQL | Hint |
|---|---|---|---|---|---|
| `PACK` | Yes | No | No | No | Deleted rows are already gone |
| `RECALL` | Yes | No | No | No | Use a transaction to be able to undo |
| `REINDEX` | Yes | No | No | No | The database maintains its indexes |
| `MODIFY STRUCTURE` | Yes | No | No | No | Use `SqlExec("ALTER TABLE ...")` |
| `INDEX ON ... UNIQUE` (or `SET UNIQUE ON`) | Yes | No | No | No | In xBase this *hides* duplicates; it isn't a constraint |
| `INDEX ON` with a key that can't be translated | Yes | No | No | No | Names the part that can't be used |
| `SET INDEX TO file.ntx` | Yes | No | No | No | Use `INDEX ON`, or a database index name |
| Any change to a table with no unique key, or a view | Yes | No | No | No | Add a primary key |
| `USE ... ORDER BY` | **No** | Yes | Yes | Yes | Use `INDEX ON` |
| `BEGIN`, `COMMIT`, `ROLLBACK TRANSACTION` | **No** | Yes | Yes | Yes | DBF has no transactions |
| `SqlExec()`, `SqlQuery()` | **No** | Yes | Yes | Yes | Needs a SQL connection |

`MODIFY STRUCTURE` is refused because today's version renames files and copies
every record into a new table. On a server that would lose constraints,
triggers, permissions and foreign keys. A version using `ALTER TABLE` could
come later.

**Settings and functions that only report something don't raise errors.** For
example, `SET DELETED ON` is common at the top of programs and simply has no
effect.

## 7. Command review

Every data command in `internal/pp/include/std.ch`:

- **Same**: works once the driver layer exists.
- **Adapt**: needs changes, or behaves differently.
- **Not valid**: raises the error in section 6.
- **Files only**: works on files and isn't affected.

### Opening and closing

| Command | SQL | Notes |
|---|---|---|
| `USE <table>` | Adapt | Resolve the name through the current database, not `FindFile`. Add `IN`. Fetches no rows |
| `USE ... ORDER BY ... FOR` | Adapt | New. See [When queries are sent](#when-queries-are-sent) |
| `USE ... VIA` | Adapt | Accepts DBF drivers only; others are an error suggesting `CONNECT` |
| `CONNECT`, `SET DATABASE`, `DISCONNECT` | Adapt | New. See [section 4](#4-connecting-and-choosing-a-database) |
| `USE ... INDEX` | Adapt | Order names, not files |
| `USE ... SHARED`, `EXCLUSIVE` | Adapt | See [Locks](#locks) |
| `USE ... READONLY` | Same | Refuse writes before they reach the server |
| `USE`, `CLOSE`, `CLOSE <alias>`, `SELECT` | Same | Saves pending changes; connection stays open |
| `CLOSE DATABASES`, `CLOSE ALL`, `CLEAR ALL` | Same | Closes tables, not connections |
| `COMMIT` | Adapt | Saves pending rows; doesn't end a transaction |
| `UNLOCK [ALL]` | Adapt | Saves, then releases advisory locks |

### Structure

| Command | SQL | Notes |
|---|---|---|
| `CREATE <table>` | Adapt | `CREATE TABLE` with a generated `id` key. The editor allows only 10-character names now |
| `CREATE ... FROM` | Adapt | Read rows by scanning, not by record number |
| `MODIFY STRUCTURE` | **Not valid** | Section 6 |
| `DISPLAY` / `LIST STRUCTURE` | Adapt | Show the connection, table and key. No last update date. Names can exceed the 10-character column |
| `DISPLAY` / `LIST STATUS` | Adapt | List connections and orders. Hide passwords |
| `COPY STRUCTURE TO` | Adapt | Writes DBF. Long names cut to 10 and kept unique |
| `COPY STRUCTURE EXTENDED TO` | Adapt | As above |

### Moving and finding

| Command | SQL | Notes |
|---|---|---|
| `GO TOP`, `GO BOTTOM`, `SKIP` | Adapt | Batched queries. Errors must stop the scan |
| `GO <n>`, `GO "<string>"` | Adapt | Finds the primary key; `EOF` if missing |
| `SEEK` (`SOFTSEEK`, `LAST`) | Adapt | Query on the order's key |
| `FIND` | Adapt | As `SEEK` |
| `LOCATE`, `CONTINUE` | Same | Simple conditions are sent to the server |

### Changing data

| Command | SQL | Notes |
|---|---|---|
| `APPEND BLANK` | Adapt | Insert happens on save |
| `APPEND` (full screen) | Adapt | Show database errors and keep what was typed |
| `APPEND FROM` (DBF, `SDF`, `DELIMITED`) | Adapt | One transaction, in batches. All rows are held in memory now |
| `REPLACE` | Adapt | Changed columns only |
| `REPLACE ... FOR/ALL` | Adapt | Row by row at first, in one transaction. One `UPDATE` later |
| `DELETE`, `DELETE ... FOR/ALL` | Adapt | **Permanent.** Asks first, see [Deleted records](#deleted-records). One `DELETE` statement later |
| `RECALL` | **Not valid** | Section 6 |
| `PACK` | **Not valid** | Section 6 |
| `ZAP` | Adapt | `DELETE` of every row, which respects foreign keys. Asks first |
| `EDIT`, `CHANGE` | Adapt | Check errors that are ignored now. `Ctrl-U` asks first |
| `BROWSE` | Adapt | As above. Avoid a count on every redraw. Read a page in one query, from the current record |
| `@ ... GET <field>`, `READ` | Same | Field width comes from the column |

### Listing and totals

| Command | SQL | Notes |
|---|---|---|
| `LIST`, `DISPLAY` | Same | Large or string keys can be wider than the 7-character `Record#` column |
| `COUNT` | Same | Done by the server when exact |
| `SUM`, `AVERAGE` | Same | As above. Decimal rounding can differ slightly |
| `TOTAL ON` | Same | Writes DBF |
| `SORT TO` | Same | Writes DBF. Every row is held in memory |
| `REPORT FORM`, `LABEL FORM` | Same | Scan like `LIST` |
| `CREATE` / `MODIFY REPORT`, `LABEL` | Same | Use only the field list |

### Orders, filters and relations

| Command | SQL | Notes |
|---|---|---|
| `INDEX ON ... TO` (`FOR`, `DESCENDING`) | Adapt | Session order. `FOR` must be translatable |
| `INDEX ON ... UNIQUE` | **Not valid** | Section 6 |
| `SET INDEX TO`, `CLOSE INDEXES`, `SET ORDER TO` | Adapt | Order names |
| `REINDEX` | **Not valid** | Section 6 |
| `SET FILTER TO` | Adapt | Simple filters are sent to the server; others are checked by Nantucket |
| `SET RELATION TO` | Same | One query per parent move. Cache child rows during scans |

### Copying

| Command | SQL | Notes |
|---|---|---|
| `COPY TO` (DBF) | Adapt | 10-character unique names, and widths for `text` columns |
| `COPY TO ... SDF` | Adapt | Format from values, not the raw buffer |
| `COPY TO ... DELIMITED` | Same | |
| `COPY TO ... IN <connection>` | Adapt | New. Creates a SQL table |

### Files and settings

| Command | SQL | Notes |
|---|---|---|
| `DIR` | Adapt | With no argument, lists the current database's tables |
| `DIR <spec>`, `COPY FILE`, `RENAME`, `ERASE`, `DELETE FILE`, `TYPE` | Files only | Never act on tables |
| `SET DELETED`, `SET CODEPAGE`, `SET EXCLUSIVE` | No effect | Text is Unicode; tables open shared |
| `SET DELCONFIRM ON/OFF` | Adapt | New. Confirms deletes; no effect on DBF |
| `SET DEFAULT`, `SET PATH` | Files only | |
| `SET SOFTSEEK`, `SET EXACT` | Same | `EXACT` changes how conditions translate |
| `SET UNIQUE ON` | **Not valid** | Raised by the next `INDEX ON` |

The dBase commands `JOIN` and `UPDATE ON` don't exist in Nantucket, so there
is nothing to adapt.

## 8. Function review

Functions behind the commands above behave as those commands do. The others:

| Function | SQL | Notes |
|---|---|---|
| `dbUseArea()` | Adapt | The driver argument is ignored now |
| `dbCreate()` | Adapt | Uses the current database |
| `dbEval()` | Same | |
| `RecNo()` | Adapt | See [Record numbers](#record-numbers) |
| `RecCount()`, `LastRec()` | Adapt | Row count, **not** the highest record number. Cache it |
| `OrdKeyCount()` | Adapt | Count with the order's `FOR` |
| `Deleted()` | Adapt | `.T.` only just after `DELETE` |
| `EOF()`, `BOF()`, `Found()`, `Used()`, `Alias()`, `Select()` | Same | |
| `RecSize()`, `Header()`, `LUpdate()` | Neutral value | 0, 0 and a blank date |
| `FCount()`, `FieldName()`, `FieldType()`, `FieldLen()`, `FieldDec()`, `AFields()`, `dbStruct()` | Same | From the mapped columns |
| `FieldPos()` | Adapt | Matching on the first 10 characters must be for DBF only |
| `FieldGet()`, `FieldPut()`, `FieldBlock()`, `FieldWBlock()` | Same | The way to reach columns whose names aren't valid xBase names |
| `RLock()`, `Lock()`, `dbRLock()`, `FLock()`, `dbRUnlock()`, `dbRLockList()`, `IsLocked()` | Adapt | See [Locks](#locks) |
| `IsShared()` | Same | `.T.` unless opened `EXCLUSIVE` |
| `NetErr()` | Same | `.T.` for a lock conflict, not a lost connection |
| `dbCodePage()` | Neutral value | `"UTF8"` |
| `IndexKey()`, `IndexOrd()`, `OrdName()`, `OrdKey()`, `OrdNumber()`, `OrdCount()`, `OrdSetFocus()`, `OrdListAdd()`, `OrdListClear()` | Same | Names come from the order, not a file path |
| `dbFilter()`, `dbRelation()`, `dbRSelect()` | Same | |

Suggested new functions:

| Function | Purpose |
|---|---|
| `dbDriver()` | Driver of the current table: `"DBF"`, `"SQLITE"`... |
| `dbSupports(cCommand)` | Lets a program ask instead of trapping an error |
| `SqlExec(cSql, [aParams])` | Runs a statement and returns the rows affected |
| `SqlQuery(cSql, [aParams], [cAlias])` | Opens a query as a read-only work area |
| `FieldIsNull(n)` | Is the field `NULL`? |

## 9. Data types

### Reading

| xBase | SQLite (declared type) | PostgreSQL | MSSQL |
|---|---|---|---|
| `C` | `CHAR`, `VARCHAR(n)`, `TEXT` | `char`, `varchar`, `text`, `uuid`, enums | `char`, `varchar(n)`, `nvarchar(n)`, `uniqueidentifier` |
| `N` | `INTEGER`, `REAL`, `NUMERIC(p,s)` | `smallint` to `bigint`, `numeric`, `real`, `double precision` | `tinyint` to `bigint`, `decimal`, `money`, `float` |
| `D` | `DATE` | `date` | `date` |
| `L` | `BOOLEAN` | `boolean` | `bit` |
| `M` | `CLOB` | `json`, `jsonb`, `xml` | `varchar(max)`, `nvarchar(max)`, `xml` |
| `T`, read-only | `DATETIME`, `TIMESTAMP` | `timestamp`, `timestamptz` | `datetime`, `datetime2`, `datetimeoffset` |
| Shown as `<binary>`, read-only | `BLOB` | `bytea`, arrays, others | `varbinary`, `rowversion`, others |

- **Numbers.** Nantucket numbers are 64-bit floating point, exact to about 15
  digits. Larger `bigint` and `decimal` values would be rounded. Keys must be
  kept in their original form inside the cursor, and a column too wide to be
  exact should be read-only rather than quietly altered.
- **Date-times.** They read as a date, like FoxPro `T` fields today. Writing
  them would lose the time, so they stay read-only until there is a date-time
  value.
- **SQLite** columns can hold any type whatever they declare. A value that
  doesn't fit is an error naming the row and column, not a silent zero. Its
  Go driver reports types as text such as `VARCHAR(20)`, to be parsed.
- **Names.** Names that differ only in case, or that contain spaces, are
  reachable with `FieldGet()`.

### Creating

| xBase | SQLite | PostgreSQL | MSSQL |
|---|---|---|---|
| `C(n)` | `VARCHAR(n)` | `varchar(n)` | `nvarchar(n)`, or `nvarchar(max)` over 4000 |
| `N(n,0)` up to 9 digits | `INTEGER` | `integer` | `int` |
| `N(n,0)` over 9 digits | `INTEGER` | `bigint` (`numeric` over 18) | `bigint` (`decimal` over 18) |
| `N(n,d)`, `F` | `NUMERIC(n-1,d)` | `numeric(n-1,d)` | `decimal(n-1,d)` |
| `D` | `DATE` | `date` | `date` |
| `L` | `BOOLEAN` | `boolean` | `bit` |
| `M` | `TEXT` | `text` | `nvarchar(max)` |

An xBase width counts the decimal point, hence `n-1`. Memos made in SQLite and
PostgreSQL become `text`, which reads back as `C`, so the created type should
be recorded or this difference accepted.

## 10. Phases

Each phase can be released on its own.

**Phase 0: make errors safe (DBF only)**
- Return and check errors in `stepFwd`, `stepBack`, `Seek` and `Sync`.
- Check the ignored calls in `screens/ui.go` and `dbcmd.go`.
- Get the tests passing, or explicitly skipped, on macOS.
- *Done when* a simulated disk error stops every scan and shows in `BROWSE`.

**Phase 1: driver layer (DBF only)**
- Add the interfaces, registry, capabilities and "not valid" error.
- Split `WorkArea`; move DBF code to its own package.
- Replace direct uses of `T`, `Path`, `Indexes` and `Buf()`.
- Use the `VIA` value, and reject unknown drivers.
- *Done when* every existing test passes with unchanged expected output, and
  `internal/vm/bench_test.go` shows no real slowdown.

**Phase 2: SQLite, read-only**
- `CONNECT`, `SET DATABASE`, `USE ... IN`, `DISCONNECT`, `DIR`.
- Moving, record numbers, types, `NULL`.
- No row query until a row is needed.
- Orders and `SEEK`, and `USE ... ORDER BY ... FOR`.
- Simple filters and `FOR` conditions sent to the server as `WHERE`.
- `LIST`, `DISPLAY`, `COUNT`, `SUM`, `BROWSE` (view), reports, `COPY TO` DBF.
- *Done when* the shared driver tests pass for reading, and a test counting
  queries shows that `USE`, an order, a filter and `GO TOP` send no row query,
  and that the first read sends one.

**Phase 3: SQLite, writing**
- `APPEND`, `REPLACE`, `DELETE`, `ZAP`, `EDIT`, `BROWSE`, change checking.
- `SET DELCONFIRM`, before any command can delete a row.
- Transactions, locks, `CREATE`, `SqlExec()`, `SqlQuery()`.
- *Done when* a version of `examples/contacts` runs on SQLite.

**Phase 4: PostgreSQL**
- Dialect, password handling, encryption, advisory locks, reconnecting.
- *Done when* the shared tests pass against a real server in CI.

**Phase 5: MSSQL**
- Dialect: no row-value comparison, so "rows after" is written out as `OR`
  conditions. `varchar` parameters must be sent as `varchar`, or indexes
  aren't used.
- *Done when* the same tests pass in CI.

**Phase 6: speed**
- More functions translated to `WHERE`; server-side `COUNT` and `SUM`.
- Single-statement `REPLACE ALL` and `DELETE ALL`; cached relations.

Phase 6 is last because it changes no results, only speed.

### Testing

- **One shared test suite, run against every driver, DBF included.** The same
  `.prg` runs on each and must give the same output, except where this
  document says it differs. This is the main protection against drift.
- Every command in section 7 gets a test for each driver: it works, or it
  raises exactly the "not valid" error and changes nothing.
- SQLite runs in the normal `go test`. PostgreSQL and MSSQL run as CI service
  containers, and are skipped locally unless a connection is set.
- Failure tests: connection lost during a scan and during a save, Ctrl-C in a
  slow query, a duplicate key in `BROWSE`, two sessions changing one row.
- Fuzz the condition translator, from Phase 2: SQL and Nantucket must select the same rows.

### Documentation to update

README ("Not done yet"), COMMANDS.md (a "valid for" note per command and the
new commands), DOCUMENTATION.md section 12, `HELP`, WHATSNEW.md, and the
release file list in the Makefile if this document should ship.

## 11. Decisions needed

| # | Question | Recommended | Alternative |
|---|---|---|---|
| 1 | What does `DELETE` do on a SQL table? | **Decided:** removes the row, after a confirmation that `SET DELCONFIRM OFF` turns off | |
| 2 | What is `RecNo()`? | **Decided:** the primary key, number or string, with no setting | |
| 3 | Does `INDEX ON` create a database index? | No, a session order | Yes: faster on big tables, but changes the server |
| 4 | Sort text by bytes or the database's rules? | Bytes, so `SEEK` and `WHILE` are reliable | Database rules: uses existing indexes, but can miss rows |
| 5 | Pad `varchar(n)` with spaces? | Yes, so existing programs work | No: more natural, but `Len()` and concatenation change |
| 6 | How are databases chosen? | `CONNECT` and `SET DATABASE`. **In review**, see [To confirm](#to-confirm) | Only `USE ... VIA ... IN`, with no current database |
| 7 | Where does `COPY TO` write? | Always DBF unless `IN` is given | The current database |
| 8 | Include all drivers in the standard build? | Yes, 13.3 MB | A separate, larger "SQL" build |

Decision 6 is needed before Phase 1, because it shapes the interfaces. The rest can wait until Phase 2 or 3.

## 12. Risks

| Risk | Reduced by |
|---|---|
| The refactor breaks DBF behaviour or damages data | Phase 1 adds no features; existing golden, fuzz and lock tests must pass unchanged |
| A familiar command is destructive on a live server (`ZAP`, `DELETE ALL`) | `SET DELCONFIRM` is ON by default; `READONLY`; transactions; clear documentation |
| A translated condition selects different rows | Always check the original condition again; fuzz tests |
| Slow scans over a network | Batches first, simple filters sent to the server from Phase 2, the rest in Phase 6 |
| Passwords leak through history, traces or packaged programs | Rules in [section 4](#passwords), with tests |
| Lost precision in large numbers | Keys kept in original form; inexact columns read-only |
| Many new dependencies | Licence test and `govulncheck` already run; optional build tags |

## 13. Adding another database later

**Another SQL database** (MySQL, MariaDB, Oracle):

1. Write a `Dialect`, usually one file.
2. Register it and link it in `internal/features`.
3. Add its licences.
4. Pass the shared driver tests.

**Another kind of source** (CSV, JSON, a web service):

1. Implement `Driver`, `Conn` and `Cursor`.
2. Report only the capabilities it has. Everything else raises "Not valid for
   current database" with no further work.
3. Add optional interfaces when speed or features call for them.

If adding one means editing a command, the driver layer is missing something
and should be fixed there.
