---
title: Neki Data Migration and Resharding
description: MoveTables, Reshard, verification, cutover, and imports
tags: neki, resharding, movetables, migration, differ, workflows, import
---

# Data Migration and Resharding in Neki

Docs: https://planetscale.com/docs/neki/data-migration · https://planetscale.com/docs/neki/replication · https://planetscale.com/docs/neki/imports/overview · https://planetscale.com/docs/neki/imports/postgres

Neki moves data online with the **Replicator**: it copies existing rows, then streams source changes to the target until you switch traffic. The source keeps serving until cutover.

## Two workflows

| Workflow | What changes |
| --- | --- |
| **MoveTables** | Move selected tables to another database, or to a shard group whose shards are not the source shards. Also imports tables from an external shard |
| **Reshard** | Redistribute declared tables from one source shard group into a target shard group in the same database. This is how you shard an imported unsharded database, or increase or decrease the number of shards for sharded tables.

During Platform Preview these are driven by **SQL metafunctions on a router** (no dashboard or CLI workflow). Mutations require the `neki_operator` role; status and report functions require `neki_viewer`. A workflow keeps running after the SQL session that created it disconnects.

## Before a Reshard

- Add the destination shards first and wait for each to have a ready primary; don't reuse the source shard as a target.
- Declare every physical base table that resolves to the source group in the data topology (including tables that inherit it from a default) and keep foreign-key-related tables in the same group. Reshard does not repoint dependent views.
- Splitting the initial authoritative group leaves authority on the original shard, so a two-way split of existing data uses three shards.

## Lifecycle

```sql
-- create (Reshard shown; move_tables_create for MoveTables). Starts unless create_stopped.
SELECT __neki.reshard_create('reshard_events','postgres','imported',
  '{"default_shard_index":"xxhash_tenant_id","key_ranges":[
     {"shard_uid":"<SHARD_2>","end":"80"},{"shard_uid":"<SHARD_3>","start":"80"}]}',
  'events_by_tenant', '{"create_stopped": true}');
SELECT __neki.workflow_start('reshard_events');
SELECT * FROM __neki.workflow_status('reshard_events');   -- wait for phase 'streaming'

-- verify with a differ BEFORE switching
SELECT __neki.differ_create('reshard_events','pre_cutover');
SELECT * FROM __neki.differ_report('reshard_events','pre_cutover');

-- switch (staged or together), then complete
SELECT * FROM __neki.workflow_switch_reads('reshard_events');
SELECT * FROM __neki.workflow_switch_writes('reshard_events');
-- or: SELECT * FROM __neki.workflow_switch_traffic('reshard_events');
SELECT __neki.workflow_complete('reshard_events');
```

Phases: `initializing` → `copying` → `streaming` (initial copy done, changes still applied). Reaching `streaming` does **not** switch traffic. `workflow_stop` and `workflow_start` preserve progress; `workflow_cancel` removes the workflow (drops target data unless `{"keep_data": true}`) and can't be used after traffic moves. `SELECT name, arguments, purpose FROM __neki.list_metafuncs();` lists what your router exposes.

Useful create options: `create_stopped`, `stop_after_copy`, `copy_batch_size`, `copy_phase_duration`, `read_from_standby` (Postgres 16+ source), `on_ddl` (`ON_DDL_ACTION_STOP` needs Postgres 14+ and a superuser source; default `ON_DDL_ACTION_IGNORE`), `skip_defer_secondary_keys`. Only `copy_batch_size` and `copy_phase_duration` change on a running workflow (`__neki.workflow_set_options`). Migration streams do not apply source DDL to the target — keep schemas compatible separately.

## Verify before cutover

A **differ** compares source and target rows. Approve cutover only when the report has `complete: true`, `mismatch: false`, no shard errors, every expected table present with `completed: true`, and no missing, extra, or mismatched rows. A clean differ is necessary but not sufficient — also confirm every table and stream was included and run an application-level check. After the differ runs, confirm all streams are `running` in `streaming` again (cutover refuses streams that aren't).

## Cutover details

A staged switch moves non-primary reads (`replica`/`rdonly`) first, then writes. During a write switch Neki buffers affected queries, stops new source writes to the moving tables, waits for changes to reach the target, then updates topology. It also synchronizes owned sequences to the maximum value on the target before switching.

To keep a way back, pass `enable_reverse_replication` when you switch writes or traffic. Neki then streams each change on the target back to the source:

```sql
SELECT * FROM __neki.workflow_switch_traffic('reshard_events', '{"enable_reverse_replication": true}');
SELECT * FROM __neki.workflow_reverse_traffic('reshard_events');   -- roll back, before workflow_complete
```

`workflow_reverse_reads` and `workflow_reverse_writes` reverse in stages. Name the original workflow. `workflow_complete` ends this rollback path. **Without reverse replication the source does not receive writes made after the switch** — don't plan to return traffic to it.

## Completing and source cleanup

`workflow_complete` retires migration resources; source data is retained by default. `{"drop_source_data": true}` truncates tables that kept the same database, schema, and name, and drops old source tables that moved to a different one. For MoveTables you can instead rename an old source table to `_<table>_old`; you cannot both rename and remove. Reshard keeps table identifiers, so it truncates moved and leaves the tables themselves in place, and it cannot rename old tables. An old source shard can be removed later if it holds no other data and isn't the authoritative group.

## Importing external Postgres

Two supported paths. Check source extensions against the profile's Extensions tab first. For help: migrations@planetscale.com.

### Online import with an external shard (recommended for production)

An **external shard** connects the Neki branch to a PostgreSQL 13+ source over TLS, or to a PlanetScale Postgres branch in the same organization. The application stays online, with a short pause in writes at the switch.

1. Add the destination shards, then add the source under **Clusters** > **External shards** or with `pscale branch external-shard create` (`pscale` v0.367.0 or later).
2. Update the data topology so the router sends queries for the imported tables to the external shard.
3. Run `__neki.move_tables_create` with `"dry_run": true` and check its reverse replication findings. A passing dry run doesn't guarantee you can switch back. Then run it again without `dry_run`.
4. Verify reads and writes on Neki as the application role, then point clients at Neki. The source still serves them until the switch.
5. Once every stream is `streaming`, run a differ (see above), then `workflow_switch_traffic` with `enable_reverse_replication`.
6. When rollback is no longer needed, run `workflow_complete`. Remove the external shard from the current data topology (`__neki.get_data_topology()`) before deleting it. An older copy can route queries back to the source.

The source needs `wal_level = logical`, an import role that can replicate, and a primary key or a unique index on `NOT NULL` columns for each imported table. Reverse replication also needs that role to set `session_replication_role`. Every destination profile must be `PS-10` or larger. Don't change the schema of imported tables until the import is complete. See the [import overview](https://planetscale.com/docs/neki/imports/overview) for grants, network access, and provider guides.

### Offline dump and restore

Use this for small databases that can stop writes, or when Neki can't reach the source. Stop source writes, `pg_dump --format=custom --no-owner --no-privileges`, `pg_restore --no-owner --no-privileges --exit-on-error` into a fresh **unsharded** Neki database, `ANALYZE`, validate (row counts, checksums, representative queries, identity inserts, roles, TLS), then cut over. Afterwards use **Reshard** to shard the tables.
