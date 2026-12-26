---
name: databases
description: Show the person's MassiCloud projects with their stages and databases, and the tables of one if asked.
argument-hint: "[project] [stage or database]"
---

# Show the databases

Asked for: $ARGUMENTS

1. Call `list_projects`. If a project was named, take the one whose name or slug fits; otherwise take them all. If there are more than five, show their names only and ask which one.
2. Call `list_databases` for each.
3. Answer with one table: project, stage, database, type, state. Put production first and mark it. Say so if a project has no database.
4. If a stage or a database was named too, call `list_tables` for it and add its tables with their columns. This works for Postgres only.

Only read. Don't read rows unless the person asks for them. If the tools are missing, ask the person to type `/mcp`, choose massicloud and sign in.
