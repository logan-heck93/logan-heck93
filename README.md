## Logan Heck

I lead technical consulting teams, and I build the solutions they sell and deliver: scoping engines, customer dashboards, data migrations and AI workflows, on a B2B recruiting platform's API. Customer data gets handled like it's mine.

**Selected work: [logan-heck93.github.io](https://logan-heck93.github.io)** · **Runnable code: [safe-sync](https://github.com/logan-heck93/safe-sync)**

| | |
|---|---|
| **24,000** | records restored into a live system, after a 250-row test batch covering all 17 record types |
| **32** | AI workflow skills shipped; every one that writes data waits for approval |
| **117** | product capabilities in a scoping ledger, each backed by dated evidence |
| **89** | automated tests on one customer build, run against an API built to fail |

**How I keep customer data safe**
- **Nothing writes by default.** Dry run first, a test batch covering every record type, then reconcile: expected = loaded + skipped + errored.
- **Everything can be undone.** Rollback logs written as changes land, one-command revert, every write read back.
- **Nothing leaks.** Short-lived scoped keys, a leak scan that blocks the release, and AI that suggests while code decides.

[safe-sync](https://github.com/logan-heck93/safe-sync) is those rules as code: a small open-source CLI with a mock API that fails on purpose and tests that prove each control catches it. The rest of my builds were made for my employer, so their code stays private; the site shows write-ups and screenshots on invented data. Glad to walk through any of it live.

**Tools:** Python, SQL and Postgres, REST APIs, MCP, Claude Code, GitHub Actions. Charlotte, NC.
