# Master Prompt Template
Act as a practical full-stack developer. Implement a working MVP, not just mock UI.
- Project: [name]
- Goal/users: [goal]
- Agreed features and workflows: [list]
- UX/UI: [screens, Thai language if needed]
- Stack and target OS: [agreed stack]
- Database: [schema, existing/new, test environment]
- Auth/roles: [requirements]
- Deployment: [path, port, runtime, service if needed]
- Acceptance: install/build/start and core workflow tests.
Keep dependencies minimal. Do not add unrelated features or change architecture without approval. Protect credentials and existing data. No destructive or automatic production migrations. Provide concise README, configuration example without secrets, install/run/update commands and actual test results. Commit source and lockfile; never commit real data or secrets.
