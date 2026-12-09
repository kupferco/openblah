# Working notes for Claude

<!-- openpocket:start -->
## Sessions started by OpenPocket

When the prompt says it comes from OpenPocket, the owner is away from the computer and
will review through a preview link, so these rules replace any local ones
about waiting for them before committing:

- You are already on the task's `feat/` branch. Commit your work there.
  Don't push, open a pull request or merge: the workflow does that.
- Don't run the app or start servers. Do run the repo's checks (typecheck,
  tests, build) before your last commit, and fix what they find.
- Never deploy, never touch production, and never change a deployed
  database.
- You can post to the pull request with `gh` (the workflow allows pull-requests
  and issues write): `gh pr comment <number> --body-file notes.md` to add a
  comment, `gh pr edit <number> --body-file body.md` to change its description.
  Find the number with `gh pr view --json number`. Before the first run ends there
  is no PR yet (OpenPocket opens it), so use `openpocket-pr.md` then. Your final message is
  stored by OpenPocket as the task's "Final answer", so answer questions there too.
- If the brief is unclear or would break a rule in this file, change nothing
  and explain why in the pull request description.

## Preview test login

Every preview build offers a one-tap sign-in as a shared test user, so the
reviewer never types credentials on a throwaway URL. When you touch login,
auth or seed data, keep these rules:

- **Preview only.** Show the credentials (prefilled, or a "Sign in as test
  user" button) only when the app runs as a preview (`APP_ENV=preview` or
  the equivalent) AND the secret `PREVIEW_TEST_PASSWORD` is set. Decide it
  on the server, or in a build flag that production builds cannot set. Never
  derive it from the URL or a query parameter. It must be off in staging and
  production, and a test must prove that.
- **The real login still runs.** The button fills in or submits the normal
  form. Do not add a bypass, a magic token or a second auth path.
- **One fixed user, never one per preview.** Email `preview-test@openpocket.invalid`,
  password from `PREVIEW_TEST_PASSWORD`. Create it in the preview seed, not
  at runtime, and never in production or staging.
- **Never in code.** The password is the repo Actions secret
  `PREVIEW_TEST_PASSWORD`, which OpenPocket manages. The preview deploy passes
  it to the preview service as an environment variable; do not commit it,
  log it, or add it to a non-preview deploy.
- **Marked as a test account.** Give the user an `is_test` flag (or claim)
  and leave it out of analytics, metrics, user counts and exports.
- **Only its own sample data.** The test user sees only seeded fake data in
  the preview database, never real user data, never prod or staging data.
  Where an app holds personal, health or billing data, scope every query by
  the user so the test user cannot see anyone else's rows.

## Screenshots for visual changes

When a task changes something you look at in a browser, the owner reviews it from screenshots first. Rules:

- Required whenever the requested change is visual: screenshots of the specific screens and states the task changed. Run the project's screenshot command for the pages the change touched (all if unsure). Skip them for non-visual tasks (docs, licence, workflows, deploy config, backend only).
- When the change adds a screen or a state, add it to `pages` in `.openpocket/screenshots.json` in the same commit.
- Screenshots are taken only from the app running locally on fake seeded data and the test login, never a real account or real personal or financial data. If you can't, say so and capture nothing.
- The contract is `.openpocket/screenshots.json`: `command` (the repo's Playwright script), `viewports` (phone, desktop), `themes` (light, dark; all four combinations by default), `pages` (`name`, `path`, optional `states`).
- Name images `<page>-<state>-<viewport>-<theme>.png` (no state: `<page>-<viewport>-<theme>.png`). Freeze animations and the clock so captures are stable.
- Never commit the PNGs, not on the task branch and not on main: write them outside the repo (for example `$RUNNER_TEMP/openpocket-screenshots/`). OpenPocket stores them in a bucket with an expiry.
- If the file or the script is missing, capture what you can with plain Playwright using the same names and say so in the final answer.
- CAD projects are different: they commit renders and a GLB, as their brief says.

## Steps only the owner can do

OpenPocket has a stage "Do it" for failures that no coding
session can fix. When a script or pipeline step fails because it needs owner
or human action (permission denied, a missing IAM role, a secret only the
owner can set, a one-time owner-only setup script), print one line before it
exits, so OpenPocket doesn't offer "Send back to fix" for it:

`::openpocket-manual::{"reason":"...","action":"...","commands":["..."],"verify":"..."}`

- `reason`: why it stopped, one plain sentence ("the deploy account lacks storage.buckets.create").
- `action`: the exact thing to do, who must do it and where.
- `commands`: what to run, in order (empty if it is a console step).
- `prerequisites` (optional): what must be set up first, e.g. `gcloud auth login`
  and `gcloud config set project <id>` for a GCP step.
- `verify`: how to tell it worked.

Text fields (`reason`, `action`, `verify`) and lists (`commands`,
`prerequisites`) each accept either a string or an array of strings; arrays
are shown one item per line.

Never write a vague "run X as owner" in a pull request or a summary. If a task
can't continue without the owner doing something by hand, use this marker (or the
`manual` field of the deploy report) so OpenPocket shows the full request: the
workspace to open, the branch to be on, the prerequisites and a prompt for
Claude Code. Say in `action` on which branch the script lives.

The deploy report works the same way. In the step "Tell OpenPocket how the deploy
went", POST to `$OPENPOCKET_URL/hooks/deploy` with the bearer secret:

```json
{"repo":"owner/name","env":"staging","sha":"<commit>","branch":"<branch>","outcome":"needs_manual",
 "runUrl":"<run page>","manual":{"reason":"...","action":"...","commands":["..."],"verify":"..."}}
```

- `outcome` is `deployed`, `failed` or `needs_manual` (an owner step; send `manual` with it).
- `env` is `staging` or `prod`; for a PR preview send `preview` and the `branch`.
- `plan`, `planHash`, `manual` and `log` may be left out or null. Too-long text is cut.
- A rejected report answers 400 with the bad fields named.

A coding session that finishes with something only the owner can do (add a secret,
run a one-time script) lists it in its final answer, one per line, so the task
shows under "Do it" until the owner taps Done:

`OpenPocket-Manual: <one short step, commands in backticks>`
`OpenPocket-Secret: <NAME of a repo secret that is missing>`

Only list steps the merge and deploy need. Do not ask for a step merging does not need (trying it on a
device, a job for a server that is not live yet): put it in the pull request description instead.

Every step you list blocks the task until the owner taps Done.

Plain text after the marker works too and becomes the reason. Use it only
for steps a person must do by hand, never for ordinary errors or test
failures. The deploy pipeline sends the log with its report to OpenPocket.

### Drafts from sketches

A `drafts/<id>-<slug>/` folder holds a sketch the owner kept (source, renders, `SKETCH.md`). It lives on a
`drafts/*` branch that deploys nowhere. When a task starts from one:

- Read `SKETCH.md` first: what was asked, which version, assumptions (such as constants copied into a CAD script).
- Integrate the draft into the real code, wire it into shared files and add tests. Don't ship the draft as it is.
- Delete the `drafts/<id>-<slug>/` folder in your commits, so it never reaches the default branch.
- Never create `drafts/*` branches or folders yourself; OpenPocket does.

### Diagnosis tasks

When the brief says `OpenPocket-Task-Type: diagnosis`, find out what is wrong and change nothing:

- Read only: code, `git log`, GitHub runs (`gh run list`, `gh run view --log`) and logs through `$DIAG_LOGS` (or `scripts/diag-logs.sh`). It reads GitHub runs, Google Cloud / Cloud Run logs and Vercel logs, never writes, and says "NOT AVAILABLE" when a source is not set up. No live data.
- Write only `docs/diagnoses/<task number>-<slug>/` (`findings.md` and files beside it). Any other changed file fails the run ("Diagnosis changed app files") and nothing is pushed.
- Never deploy, merge, close, re-run or edit app code, config, workflows or data. Suggest fixes, never make them.
- `findings.md` has the sections Summary (two plain sentences), Timeline, Root cause (ending with `Confidence: confirmed|likely|guess`), Could not confirm, Suggested fixes (numbered, `(size: small, risk: low, kind: preview)`), Ruled out. Redact secrets and personal data.
- Merging a diagnosis keeps the document on main; nothing deploys.

### Project memory

`.openpocket/memory.md` is the project's curated map (architecture, glossary, gotchas, file index). Read it first.

- Only a memory refresh task (brief says `OpenPocket-Task-Type: memory`) may change it, and it may write only `.openpocket/memory.md` and `.openpocket/memory/`. Any other changed file fails the run ("Memory task changed app files") and nothing is pushed.
- Any other task never edits it. If it was wrong or missing something, add one line `OpenPocket-Memory: <what is wrong>` to your final answer.
- Keep it under about 4,000 tokens; mark each item that points at a file with `source: <repo path>`; never put secrets or an earlier task's conversation in it.


## Telling OpenPocket about previews and deploys

OpenPocket learns a preview is ready, and that a production deploy finished, only
from steps in the app's own workflows. Both use the repo secrets `OPENPOCKET_URL`
and `OPENPOCKET_HOOK_SECRET`. Use a plain inline `curl` step, as below. Do not
use `uses: <repo>/.github/actions/report`: GitHub shares a private repo's actions only
with other private repos, so it fails at setup in public repos and in anyone else's.
The step skips when the secrets are unset and never fails the job:

```yaml
# after the preview deploy
- name: Report preview to OpenPocket
  env:
    OPENPOCKET_URL: ${{ secrets.OPENPOCKET_URL }}
    OPENPOCKET_HOOK_SECRET: ${{ secrets.OPENPOCKET_HOOK_SECRET }}
    BRANCH: ${{ github.head_ref || github.ref_name }}
  run: |
    [ -n "$OPENPOCKET_URL" ] && [ -n "$OPENPOCKET_HOOK_SECRET" ] || { echo "OpenPocket secrets not set; skipping."; exit 0; }
    jq -n --arg repo "${{ github.repository }}" --arg branch "$BRANCH" --arg url "<preview url>" --arg sha "${{ github.event.pull_request.head.sha || github.sha }}" '{repo:$repo,branch:$branch,url:$url,sha:$sha}' |
      curl -sS --retry 3 --retry-all-errors --connect-timeout 5 -m 20 -X POST "$OPENPOCKET_URL/hooks/preview" -H "Authorization: Bearer $OPENPOCKET_HOOK_SECRET" \
        -H "Content-Type: application/json" --data-binary @- || echo "::warning::Could not tell OpenPocket the preview is ready. Re-run this job to send it again."
# after the production deploy, on success and on failure
- name: Report deploy to OpenPocket
  if: always()
  env:
    OPENPOCKET_URL: ${{ secrets.OPENPOCKET_URL }}
    OPENPOCKET_HOOK_SECRET: ${{ secrets.OPENPOCKET_HOOK_SECRET }}
    OUTCOME: ${{ job.status == 'success' && 'deployed' || 'failed' }}
  run: |
    [ -n "$OPENPOCKET_URL" ] && [ -n "$OPENPOCKET_HOOK_SECRET" ] || { echo "OpenPocket secrets not set; skipping."; exit 0; }
    jq -n --arg repo "${{ github.repository }}" --arg sha "${{ github.sha }}" --arg outcome "$OUTCOME" \
      --arg run "${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}" \
      '{repo:$repo,env:"prod",sha:$sha,outcome:$outcome,runUrl:$run}' |
      curl -sS -X POST "$OPENPOCKET_URL/hooks/deploy" -H "Authorization: Bearer $OPENPOCKET_HOOK_SECRET" \
        -H "Content-Type: application/json" --data-binary @- || true
```

The calls themselves, header `Authorization: Bearer $OPENPOCKET_HOOK_SECRET`, JSON body:

```sh
# preview ready (branch = the PR's head branch, sha = the commit the preview was built from; a preview task
# is Ready only when its preview is from the PR's latest commit)
curl -sS -X POST "$OPENPOCKET_URL/hooks/preview" -H "Authorization: Bearer $OPENPOCKET_HOOK_SECRET" \
  -H "Content-Type: application/json" -d '{"repo":"owner/name","branch":"feat/x","url":"https://...","sha":"<head sha>"}'
# production deploy result: outcome is deployed or failed, sha the deployed commit
curl -sS -X POST "$OPENPOCKET_URL/hooks/deploy" -H "Authorization: Bearer $OPENPOCKET_HOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"repo":"owner/name","env":"prod","sha":"<sha>","outcome":"deployed","runUrl":"<run page>"}'
```

A workflow that deploys to production without the deploy report leaves its
tasks stuck on "Going live". Add the step when you touch that workflow.
<!-- openpocket:end -->

<!-- openpocket-stack:start -->
## App stack rules (OpenPocket)

- Use the stack that is already here: Node (LTS), TypeScript, npm, Vite with React for the
  front end, Node functions in `api/*.ts` for the back end (Vercel). One repo, one `package.json`.
- Never add Next.js, and never switch the front end framework, bundler or package manager.
- The database schema lives only in `db/schema.sql`, as declarative SQL. Edit that file for
  any schema change. Never write migration files.
- Put `needs_database` (on its own line) in the pull request description when the change
  needs a database or changes the schema. Leave it out otherwise.
- No secrets in code, tests, logs, commits or pull request text. Read them from environment
  variables and list the names you need in the pull request description.
- Do not deploy, and do not touch production or any deployed database. Pushing the branch is
  enough; previews are built from it.
- Add or update a test for what you change, and run typecheck, tests and build before you finish.
<!-- openpocket-stack:end -->
