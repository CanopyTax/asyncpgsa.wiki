There are two ways to use this library, the first is by establishing a pool, and using that. The next is a singleton called PG. This manages a pool for you and makes it easy to call from module to module without having to pass anything around.

# PG Singleton

## Init
Before you can run any queries you first have to initialize the pool

```python
await pg.init(
    host=HOST,
    port=PORT,
    database=DB_NAME',
    user=USER,
    # loop=loop,
    password=PASS,
    min_size=5,
    max_size=10
)
```

## Query
Query is for making read only select statements. This method will create a prepared statement for you and return
a cursor object that will get a couple rows at a time from the database. This is great for select statements with lots of results.

```python
from asyncpgsa import pg

async with pg.query(query) as cursor:
    async for row in cursor:
        a = row.col_name
```

## fetch
Want to run a simple statement and get the results as a list? Fetch is for you.

```python
from asyncpgsa import pg

for row in await pg.fetch(query):
    a = row.col_name
```

## fetchrow
This is just like fetch, but only returns a single row. Good for insert/update/delete calls.


```python
from asyncpgsa import pg

row = await pg.fetchrow(query)
a = row.col_name

## fetchval
Like fetch row but also only a single column. Dont bother getting the whole row when you only need a single value

Column is a 0 index value.

```python
from asyncpgsa import pg

value = await pg.fetchval(query, column=0)
```

## Transaction
Everything is wrapped in a transaction for you, but if you need to do multiple things in a single transaction, then 
establish a transaction using an `async with` block. Commits and rollbacks will be handled for you.

```python
from asyncpgsa import pg

async with pg.transaction() as conn:
    for row in await conn.fetch(query):
        a =  row.a

    await conn.fetchval(update_query)
```

## Begin
Begin is the same as transaction, you just get to choose which word you like best
```python
from asyncpgsa import pg

async with pg.begin() as conn:
    for row in await conn.fetch(query):
        a =  row.a

    await conn.fetchval(update_query)
```

# Pool