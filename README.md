# malloyyo-walkthrough-model

A tiny Malloy model used to exercise a Malloyyo-hosted instance end to end: add the
dataset, set the warehouse credentials from the CLI, run a query.

It reads one table, `orders`, from a Postgres warehouse. Every connection value —
host, database, user, password — is an `{ "env": … }` reference in
[malloy-config.json](./malloy-config.json), so this repository holds no hostnames and
no credentials. On a hosted instance those four variables come from:

```bash
malloyyo cloud secrets set <instance> --stdin < warehouse.env
```

The table it expects:

```sql
create table orders (
  id int primary key,
  region text not null,
  product text not null,
  amount numeric(10,2) not null,
  ordered_on date not null
);
```
