# MassiCloud for Claude Code

Look at your MassiCloud databases, tables and logs, make backups, run SQL and write code with the MassiCloud SDK, all from Claude Code.

## Use it

1. In Claude Code, install the plugin: `/plugin install massicloud --marketplace massicloud/claude-plugin`
2. In Claude Code, type `/mcp`, choose **massicloud** and sign in. A MassiCloud page opens in your browser. Choose **Only read** or **Read and change**.
3. Ask in your own words: "which tables does my shop project have?", "why did requests fail this morning?", "make a backup of main".

Or use a command:

| Command | What it does |
|---|---|
| `/massicloud:databases` | Shows your projects, stages and databases |
| `/massicloud:errors` | Shows the latest failed requests and what is behind them |
| `/massicloud:migration` | Writes a migration, tries it in development and leaves production to you |

It also teaches Claude the MassiCloud SDK, stages and access rules, and how to move an app from Supabase.

A change in production is refused until the stage is named, and Claude is told to ask you first. It can never delete a project or manage members.

What Claude reads goes to the company that runs the AI. Prefer a development stage with made-up data.

Access ends after 90 days, or when you delete it in the portal under **Settings**, **Access tokens**.

[Documentation](https://docs.massicloud.work/concepts/ai-tools/) · support@massidigits.com
