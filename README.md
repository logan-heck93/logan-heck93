## Logan Heck

I lead a customer-facing consulting team at a B2B software company, and I build the solutions my customers and my team run on: data migrations, AI workflows over a product API, and custom tools built from discovery calls. I work mostly post-sale, and pre-sale when a deal needs a working prototype.

**The hard part is rarely the code. It's security.** Every build here touches someone else's live business data, so I design for that first:

- **Writes are reversible.** Backup export before any change, a small test batch covering every record type, and a reconcile at the end: loaded + skipped + errored must equal what we started with.
- **Access is short-lived and scoped.** Tokens we issue expire on a date we set. Keys never appear in output and are deleted at the end of an engagement. No customer database access without explicit sign-off.
- **AI assists, code decides.** An assistant can draft, suggest and summarise, but the data steps stay as fixed code with checks. Models invent columns and report success they didn't have.
- **Customer work stays separated.** Internal repos and customer-facing repos are kept apart so one customer never sees another's work.

### What's here

| Repo | What it shows |
|---|---|
| [how-i-ship-customer-solutions](../../how-i-ship-customer-solutions) | The security and safety practices above, written up in full |
| Case studies (coming) | Problem → approach → architecture → security choices, with screenshots on invented data |
| [job-radar](../../job-radar) | A working tool: pulls roles from 200+ company job boards, filters them and tracks status |

Most of what I build for work stays inside the company. These repos show how I think and work, not anyone's internal code. Happy to walk through any of it live.

**Tools:** Python, SQL and Postgres, REST APIs, MCP, Claude Code, GitHub Actions.

Charlotte, NC.
