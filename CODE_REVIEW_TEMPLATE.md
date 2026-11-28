# Code Review Template
Repository/ref: [URL/SHA]
Target environment: [OS/runtime/DB]
Inspect entry point, package/lockfile, config, build/start, routes, database writes, auth and deployment relevant to this target.
| Priority | Evidence (file/line/log) | Impact | Minimal fix |
|---|---|---|---|
| P0 | | Blocks safe test or critical operation | |
| P1 | | Functional issue; safe to test | |
| P2 | | Optional improvement | |
Decision: ready for test / blocked. Distinguish inspected code, actual CI results and unverified assumptions. Do not demand unrelated platforms or speculative refactors. Provide next command or focused fix prompt.
