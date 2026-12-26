---
name: migration
description: Prepare a database migration for a MassiCloud Postgres database - write the SQL file with its way back, try it in development, and leave production to the person. Use when tables, columns, indexes or access rules have to change.
argument-hint: "[what should change]"
---

# Prepare a migration

What should change: $ARGUMENTS

This is for changing tables. To move a whole project from Supabase, use the switch-from-supabase skill.

1. **Look first.** `list_projects`, `list_databases`, then `list_tables` in the stage that the change is for. Say which project, stage and database you work on. Ask if more than one fits.
2. **Write the file.** If there is a `massicloud.config.json`, use its `migrations_dir`, and the naming and layout of the migrations that are there. `massicloud migrate new <name>` makes an empty one if the command line is installed. The SQL goes under the lines `-- +migrate Up` and `-- +migrate Down`. Without a config, ask where the person keeps migrations.
   - Write the way back too. If something can't be brought back, such as a dropped column, say so in a comment.
   - A new table gets `ENABLE ROW LEVEL SECURITY` and its policies in the same file.
   - A new `NOT NULL` column on a table with rows needs a default, or three steps: add it, fill it, then require it.
   - Prefer adding to changing: an old version of the app may still run. Remove things in a later migration.
3. **Show it.** Say in plain words what it changes, what it deletes, and what it may lock on a big table.
4. **Try it in development,** if the person agrees. Use `massicloud migrate up --stage development`, which remembers what was applied. It needs `MASSICLOUD_SERVICE_KEY` in the environment, which the person sets: never ask for the key in the chat. Don't apply the file with `run_sql`: the command line wouldn't know about it and would apply it again. Without the command line, check the SQL with `run_sql` between `BEGIN;` and `ROLLBACK;` in development.
5. **Stop before production.** Offer a `create_backup` of the production database. Then give the person the command, `massicloud migrate up --stage production`, to run themselves. Don't run it for them.
