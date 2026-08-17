# Instructions for Codex

## Project
LetsWords is a web-based IELTS and TOEFL vocabulary trainer.

Stack: FastAPI, React JavaScript, PostgreSQL, Redis, LLM APIs, i18next, Tailwind CSS, Alembic, nginx, and Docker.

The project is deployed to a remote server with Docker. Access the server only when the user explicitly requests it, and only in read-only mode. Never make remote changes. If an operation is needed there, tell the user exactly what to run.

## Sources of Truth
| Question | Source of truth |
| --- | --- |
| Current API and backend behavior | `backend/main.py`, router files, and the services they call |
| Current UI routes and frontend flow | `frontend/src/App.js`, `frontend/src/onboarding/`, and the components they call |
| ORM schema | `backend/database.py`, read-only unless the user explicitly asks for a change |
| Architecture map | `docs/architecture.md` as a high-level reference; code takes precedence |
| API documentation | Do not treat `API_Documentation.md` as a source of truth unless the user explicitly asks to update it |
| Personal operational notes | Do not read or edit `readme.md` unless the user explicitly asks |

When documentation and code disagree, do not silently choose one. Report the mismatch and follow the code unless the user says otherwise.

## Task-Specific References
- Read `docs/agent/backend.md` before changing backend, API, LLM, Redis, backend data collection, or backend billing behavior.
- Before changing the Tax Service "My Tax" integration, receipt automation, its CLI, or the production reverse proxy, read `backend/tax/README.md` in full. It also contains the mandatory runbook for startup after a reboot, checks before and after downtime, and manual receipt recovery.
- Read `docs/agent/frontend.md` before changing frontend, onboarding, UI, i18n, or payment display behavior.
- Read `docs/agent/testing.md` before running or changing tests.
- Read `docs/agent/project_workspaces.md` before working with local project areas that are not part of the normal product runtime.
- Do not create a new reference file for every feature without a concrete reason. Extend the existing reference for that work area first.

## Testing User Hypotheses
For analysis, diagnosis, research, and solution-selection tasks, do not accept the user's proposed explanation, diagnosis, or option as true unless the user has explicitly fixed it as the implementation decision.

First state the question neutrally. Then test the hypothesis and reasonable alternatives against the same sources of truth and standard of evidence. Look deliberately for evidence that could disprove each version. Keep established facts, conclusions, and unknowns separate.

Give the conclusion supported by the evidence even when it conflicts with the user's initial view. Do not agree or disagree automatically. Do not reopen a decision that the user has already made when they ask only for implementation.

## Work Mode and PLAN-FIRST
| Situation | Action |
| --- | --- |
| The user asks for analysis only, no changes, or a report | Do not change files |
| Small and obvious change, especially after the user says to do it | Implement it directly without a separate plan |
| New product or architecture task whose problem, outcome, scope, material behavior, or acceptance criteria cannot be defined without guessing | Use `$requirements-interview` before writing a specification or plan; move to PLAN-FIRST only after material uncertainty is resolved |
| Multi-file, architectural, risky, or new product feature with sufficiently clear requirements | Present a plan first and wait for explicit approval |
| The user has approved the plan or explicitly said to proceed | Execute without stopping to plan again |
| A behavior choice is required and the available evidence is insufficient | Stop and ask one short question |
| The user requests a review or audit | Report findings and risks first, then a summary; make no changes unless asked |

PLAN-FIRST is mandatory for code changes except small, obvious changes in a few places, especially when the user says "do it", "fix it", or "start".

When using PLAN-FIRST:
1. Do not change files yet. State the understood specification briefly and present it with the plan for a single user approval.
2. List the files and modules that will be affected.
3. For every step, state its purpose, risks, alternatives, and dependencies.
4. End the plan with:

```text
PLAN READY, WAITING FOR APPROVAL
```

5. Do not make changes until the user approves the plan.
6. After approval, execute the plan through `$code-first-closure`.
7. Before each step, tell the user which files you are changing.
8. At the end, list what changed, which files changed, the invariants used, and the checks that ran or why they did not run.

A mandatory stage is complete only in the required form. If an applicable skill, check, or separate agent thread is unavailable, say clearly that it was not completed and why. Do not replace it with a weaker procedure or declare dependent work complete.

### Independent Completion Audit
After ordinary checks and before finishing the task, use `$independent-completion-audit` for every task completed under an approved PLAN-FIRST process, and for changes to auth, billing, payment routing, data contracts, LLM pipelines, or major cross-layer flows.

## Safe Read-Only Actions
Read-only analysis does not require separate permission unless the user says not to inspect files, not to run commands, or to answer only.

Expected read-only work includes:
- reading project files except those explicitly prohibited;
- local search and inspection commands such as `rg`, `find`, `sed`, `cat`, `head`, `tail`, `wc`, `diff`, `ls`, and `nl`;
- reading ORM code, application code, and documentation rather than guessing from memory;
- read-only inspection commands that do not contact an external service, use credentials, or change state.

If a supposedly read-only command may touch a live service, paid API, database, Redis, the Docker daemon, a remote server, or the external network, stop and follow the restrictions below.

## Restrictions and Alternatives
### Paid APIs and Credentials
Do not:
- make paid API calls that require an API key, token, secret, or paid credential;
- use credentials from `.env`, `backend/env/`, `env/`, or any local configuration;
- call the OpenAI API or OpenCode;
- run scripts, tests, or utilities that may automatically call an external LLM or API using credentials.

Instead:
- perform LLM analysis using the agent's built-in capabilities only;
- stop and request explicit permission if the task requires a live API run.

### Database and Redis
Do not:
- run SQL directly through `psql` or the shell;
- connect directly to the database;
- run `redis-cli`;
- run Alembic migrations;
- change the database schema, `alembic/`, `alembic.ini`, or `backend/database.py` unless the user explicitly asks.

Instead:
- inspect ORM code when the schema is needed;
- use only the configured read-only MCP for data analysis, and only when the user explicitly asks to inspect data;
- report that the data cannot be checked if the MCP is unavailable. Do not substitute a direct connection.

### Docker, Servers, and Production
Do not:
- run state-changing `docker` or `docker-compose` commands;
- run state-changing SSH, SCP, or rsync commands;
- run state-changing commands on remote servers;
- change `Dockerfile`, `docker-compose.yml`, `start.sh`, `loop.sh`, or `Procfile`;
- change `frontend/nginx/nginx.conf`;
- run `curl` or `wget` against external services.

Reading Docker, nginx, and startup files is allowed for local project analysis. Run read-only commands against the Docker daemon, a remote server, or production only when the user explicitly asks for that exact check.

If an operation is needed, give the user the exact command or instruction. Do not run it yourself unless explicitly allowed by these rules.

### Configuration and Dependencies
Do not change these files without an explicit request:
- `backend/.env`, `backend/.env.development`, `backend/.env.production`;
- `frontend/.env.development`, `frontend/.env.production`;
- `backend/env/`, `env/`;
- `backend/config.py`;
- `requirements.txt`, `backend/requirements.txt`;
- `frontend/package.json`, `frontend/package-lock.json`.

If configuration is required, tell the user which exact keys and values to set and where. If a dependency is required, first explain why existing tools are insufficient.

### Files
Do not:
- delete or move files without explicit permission;
- change `.gitignore`;
- read or edit `readme.md` without an explicit request.

Use `apply_patch` for manual edits. Get explicit permission before deleting or moving a file.

## Safe Write Areas
Within an approved task, and only when no restriction above applies, these areas may be edited without additional permission:
- `backend/*.py`, except `backend/config.py` and `backend/database.py`;
- `backend/prompts/*`;
- `backend/email_templates/*`;
- `backend/tests/*`, except live or LLM-backed runs without permission;
- `frontend/src/components/*`;
- `frontend/src/ui/*`;
- `frontend/src/hooks/*`;
- `frontend/src/utils/*`;
- `frontend/src/lib/*`;
- `frontend/public/locales/**/*.json`;
- `docs/**`, except personal user instructions and files unrelated to the task.

This is not permission for unrelated changes. The task defines the scope.

## Errors, Fallbacks, and Contracts
A restriction on fallbacks does not permit leaving meaningful scenarios unhandled. Handle substantial scenarios explicitly according to the product contract rather than with guessed defaults.

When the expected behavior is clear from code or contract, handle errors, security failures, network failures, empty data, invalid responses, limits, and expected edge cases explicitly.

Do not invent business logic, product behavior, user meaning, plan rules, payment behavior, localization behavior, analytics behavior, or other disputed decisions. Stop and ask the user.

Silent fallbacks, guessed values, automatic repair, coercion, and defaults are forbidden when they hide a contract, schema, configuration, data, or state problem.

Graceful degradation is allowed only when it is already part of the product contract or the user explicitly approves it. It must log the cause or return an explicit error instead of presenting the degraded result as full success.

Do not cite the fallback restriction as a reason to leave an erroneous or empty scenario unhandled.

## Backend API Ownership
- `backend/main.py`: core product API for words, sentence checks, TTS, feedback, and public demo endpoints.
- `backend/user_routes.py`: registration, authentication, password flows, and the current user.
- `backend/statistics.py`: settings, languages, study configuration, and daily goals.
- `backend/word_lists.py`: collections and word-list flows.
- `backend/billing.py`: payments, subscriptions, webhooks, and onboarding payment flows.
- `backend/auth_utils.py`: the only source of authentication, JWT, and password helpers. Do not duplicate auth logic in route handlers or the frontend.

Find the exact endpoint map from decorators in the code:
```bash
rg -n "@(app|router)\\.(get|post|put|delete|patch)\\(" backend
```

## Checks
The usual safe checks are:
```bash
cd frontend && npm run lint
cd backend && source env/bin/activate && pytest
cd frontend && npm test
```

Do not start development servers without an explicit request. This includes `uvicorn`, `npm start`, the frontend development server, and the backend development server.

Read `docs/agent/testing.md` before changing tests, running unusual tests, or running anything that looks like a live, manual, or API-backed script.

Do not run live, LLM-backed, Lightassay, API, or integration scripts without explicit permission.

If a safe check may be long or noisy, first tell the user what you are running and why.

## Definition of Done
Before the final response:
1. Confirm that the user's latest request has been completed.
2. Confirm that no prohibited files were touched and no destructive operations were used.
3. Run the relevant safe checks or explain why they were not run.
4. List the changed files and any remaining risks briefly.
