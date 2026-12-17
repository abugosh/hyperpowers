# Forge Detection

Single source for how hyperpowers skills detect and talk to a code forge
(GitLab via `glab`, GitHub via `gh`), and how they degrade when no forge is
reachable. Consumers cite this file and use the commands as given — never
restate or reinvent them locally.

## Purpose

Any skill that needs MR/PR metadata, wants to post a comment, wants to
submit an approval (e.g. peek), or needs to read or file a forge issue
(fixing-bugs, opt, intuition) does host detection once, using the idiom
below, then follows the degradation ladder to decide what's actually
available. This keeps forge commands in one place so they don't drift
between skills.

## Detection

```bash
# 1. Get the remote URL — prefer upstream, fall back to origin
url="$(git remote get-url upstream 2>/dev/null || git remote get-url origin 2>/dev/null)"

if [ -z "$url" ]; then
  # Both lookups failed: there is no remote configured at all, so land on the
  # no-forge path directly (rung 3). Normal for local-only repos, including
  # scratch repos used in pressure testing — not an error condition. Short-
  # circuit here so we never reach the host probes below.
  forge=none
else
  # 2. Derive the host from the URL. git remote get-url returns a full URL,
  #    not a bare host, and it comes in three shapes:
  #      git@host:owner/repo.git        (scp-style SSH)
  #      ssh://git@host/owner/repo.git  (ssh:// URL)
  #      https://host/owner/repo.git    (HTTPS URL)
  #    Strip scheme, then user@, then everything from the first : or / .
  host="$url"
  host="${host#*://}"    # drop scheme:// if present (https://, ssh://)
  host="${host#*@}"      # drop user@ if present (git@, ssh user)
  host="${host%%[:/]*}"  # keep up to the first : or / — the bare host

  # 3. Dispatch on the host
  case "$host" in
    github.com) forge=gh ;;
    gitlab.com) forge=glab ;;
    *)
      # Self-hosted: probe auth directly, don't guess from the hostname string.
      # Self-hosted GitLab URLs rarely contain the word "gitlab".
      if glab auth status --hostname "$host" >/dev/null 2>&1; then
        forge=glab
      elif gh auth status --hostname "$host" >/dev/null 2>&1; then
        forge=gh
      else
        forge=none  # no-forge path; ask the user only if they claim an MR exists
      fi
      ;;
  esac
fi
```

Do NOT probe with `glab repo view` / `gh repo view` — those make network
calls and conflate "wrong forge" with "not authenticated," which is exactly
the ambiguity the auth-status probe avoids. The auth probe only works for
hosts the user has already run `glab auth login --hostname <host>` against
(upstream limitation: gitlab-org/cli#8010) — a self-hosted host the user has
never authenticated against looks identical to "no forge available."

## Degradation ladder

Consumers must state which rung they ran at — never silently downgrade.

1. **Forge CLI available + MR/PR exists** — full metadata (title,
   description, comments, review state — approvals, decision, resolved and
   open threads — and diff) via the Read commands below.
2. **CLI available, no MR/PR found for the branch** — fall back to commits +
   diff intent (`git log`, `git diff`); note explicitly that no MR/PR was
   found.
3. **No CLI, no auth, or no remote configured** — commits + diff intent
   only; any draft comment becomes copy-paste text for the user to post
   manually rather than an API call.

## Read commands

### GitLab (glab)

```bash
# Full REST MR object: description, title, iid, source_branch, target_branch,
# web_url, state (`opened`, `locked`, `merged`, or `closed` — only `opened`
# is open), and author (the MR's own author — `author.username` on this forge)
glab mr view [<iid>|<branch>] -F json

# Open (unresolved) discussion threads
glab mr view <iid> --comments --unresolved

# Closing issues — a SEPARATE command, not present in `mr view` output
glab mr issues [<iid>|<branch>]

# Diff
glab mr diff [<iid>|<branch>] --raw
```

#### Review state (GitLab)

```bash
# Approvals (Free tier): who approved and when. NO SHA — approved_at is a
# timestamp only, not tied to a commit. `:id` expands to the current
# directory's project; `glab api` has no `--repo` flag, so reviewing another
# project requires the URL-encoded full path in place of `:id`.
glab api projects/:id/merge_requests/<iid>/approvals

# Discussion threads with resolution state: per-note `resolvable`, `resolved`,
# `resolved_by`, `resolved_at`, `author.username` (who wrote that note), and
# `position.new_path`/`new_line`. There is no discussion-level
# resolved flag — a thread counts as settled only when
# every resolvable note in it is resolved. Non-resolvable notes (plain MR
# comments, including a posted peek comment) ride in the same array with
# `resolvable: false`. --paginate walks all pages.
glab api projects/:id/merge_requests/<iid>/discussions --paginate
```

`glab mr view <iid> --comments` is the human-readable alternative (TTY marks
✓ resolved / ⚠ unresolved; add `-F json` for a `Discussions` array, gated to
glab >= v1.37.0; the `--resolved`/`--unresolved` filters are gated to glab >=
v1.88.0). `approval_state` and `glab mr approvers` are Premium/Ultimate-only
and silently omit their data on Free tier — do not use either as the primary
read.

### GitHub (gh)

```bash
# No-arg form resolves the current branch's PR. `state` is `OPEN`, `CLOSED`,
# or `MERGED` — only `OPEN` is open. The trailing `author` field is the PR's
# own author — `author.login` on this forge. `number` is the operand the
# Approve write below takes.
gh pr view [<number>|<url>|<branch>] --json number,title,body,state,baseRefName,headRefName,closingIssuesReferences,files,commits,author

# Diff: file list, then the patch itself
gh pr diff [<target>] --name-only
gh pr diff [<target>]
```

#### Review state (GitHub)

```bash
# reviews[]: author.login, state (APPROVED/CHANGES_REQUESTED/COMMENTED/
# DISMISSED/PENDING — PENDING entries are unsubmitted, ignore them),
# submittedAt, commit.oid (the SHA the review was submitted against);
# auto-paginates past 100. latestReviews: one per reviewer, no commit.oid.
# reviewDecision: APPROVED/CHANGES_REQUESTED/REVIEW_REQUIRED, nullable.
# comments: conversation comments only (not inline review-thread comments);
# auto-paginated.
gh pr view [<number>|<url>|<branch>] --json reviews,latestReviews,reviewDecision,comments

# Thread resolution is GraphQL-only — REST carries no resolution field.
# The query declares $endCursor and selects reviewThreads(first: 100,
# after: $endCursor) with pageInfo { hasNextPage endCursor }, so --paginate
# is at least well-formed against this connection; whether --paginate walks
# a connection nested under pullRequest (rather than top-level) is
# unconfirmed (see C7). -F owner='{owner}' -F repo='{repo}' has gh
# substitute the placeholders from the current directory's repo. Each comment
# node carries `databaseId` — the REST comment id the thread-reply write
# command below needs; the FIRST node of a thread is its top-level comment.
gh api graphql --paginate -F owner='{owner}' -F repo='{repo}' -F number=<number> -f query='
  query($owner: String!, $repo: String!, $number: Int!, $endCursor: String) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $number) {
        reviewThreads(first: 100, after: $endCursor) {
          nodes {
            isResolved
            isOutdated
            path
            line
            resolvedBy { login }
            comments(first: 100) {
              nodes { databaseId author { login } body path line createdAt }
            }
          }
          pageInfo { hasNextPage endCursor }
        }
      }
    }
  }'
```

`reviews`/`reviewDecision`/`comments` require gh >= v1.9.0; `latestReviews`
requires gh >= v2.5.0. REST endpoints (`/pulls/{n}/reviews`,
`/pulls/{n}/comments`) carry no resolution field — thread resolution is
reachable only through the GraphQL query above.

`closingIssuesReferences` requires gh >= v2.72.0 (2025-05); on older gh the
field is absent from `--json` output.

### Author fields

An identity comparison — is this comment mine? did a reviewer speak after my
last reply? — needs two operands, and each forge names them differently. Both
come from reads already listed above; no extra call is needed.

| | The target's own author | The author of one comment/note |
|---|---|---|
| GitHub | `author.login`, from the `gh pr view --json ...,author` read | `author.login`, on `reviews[]` and on every `reviewThreads` comment node in the GraphQL query |
| GitLab | `author.username`, from `glab mr view -F json` | `author.username`, on every note from `discussions --paginate` |

Match on the login/username, never on the display `name` beside it — display
names are user-editable and need not be unique.

### Identity (the caller's own login)

The approve write below needs a third operand beside the two Author fields:
the login the CLI is authenticated as, so a consumer can refuse to approve
its own target. One read per forge; neither is covered by the reads above.

```bash
# GitHub: the authenticated user's login. --jq is native to gh api.
gh api user --jq .login

# GitLab: glab api has no --jq; pipe through jq. Never parse
# `glab auth status` — it writes to stderr for humans and its shape is unpinned.
glab api user | jq -r .username
```

Compare the result with the target's own author operand from the Author
fields table on the login/username, never the display name. Empty output
or a non-zero exit means identity is unknown, not "not the author" (C11).

## Write commands

When a write goes out is the consumer skill's rule, not this file's: opt
delivers what its disposition table produced (`skills/opt/SKILL.md`,
Step 7), peek on its own election (`skills/peek/SKILL.md`, Step 6), and
finishing-a-development-branch what its MR path names.

Two shapes, and they are not interchangeable. A **new top-level comment**
opens its own conversation on the MR/PR — right for a standalone statement
posted once, such as peek's draft comment. A **thread reply** appends into an
existing review thread — right whenever the consumer answers one particular
reviewer comment, because it is the only form that leaves the answer where the
question was asked, and the only one a later read of that thread returns.
Answering N threads with the top-level form loses the thread anchor on both
forges and, on GitHub, `--edit-last` overwrites each previous answer by design
instead of adding one.

### New top-level comment

```bash
# GitLab: --unique makes repeated calls idempotent
glab mr note create <iid|branch> -m "<text>" --unique
# Fallback for older glab without the `note create` subcommand:
glab mr note <iid> -m "<text>"

# GitHub: idempotent UPDATE of the caller's own last comment, falling back to
# a new one. It edits rather than appends, so use it only where a single
# standing comment is intended — never for a series of distinct replies.
gh pr comment <target> --body "<text>" --edit-last --create-if-none
```

### New open thread

A thread that stays unresolved until someone resolves it, so a project that
requires resolved threads cannot merge past it. GitHub has no such thread on
the conversation: it has to sit on a file the PR changes.

```bash
# GitLab: a comment is a resolvable thread unless --resolvable=false is passed.
glab mr note create <iid> -m "<text>"

# GitHub: a file-level review comment. <path> is a file in the PR's diff.
gh api "repos/{owner}/{repo}/pulls/<number>/comments" \
  -f body="<text>" -f commit_id="<head sha>" -f path="<path>" -f subject_type=file
```

### Images in a description

```bash
# GitLab: prints JSON whose `markdown` field is pasted into the description.
glab api projects/:id/uploads --form "file=@<absolute path>" | jq -r .markdown
```

GitHub has no API for this: describe what the image shows.

### Thread reply

```bash
# GitLab: append a note to an existing discussion. <discussion_id> is the `id`
# of the discussion object from the `discussions --paginate` read above;
# passing a field makes the request a POST.
glab api projects/:id/merge_requests/<iid>/discussions/<discussion_id>/notes -f body="<text>"

# GitHub: reply into an existing review thread. <comment_id> must be that
# thread's TOP-LEVEL comment — the `databaseId` of the FIRST node in its
# `comments` from the reviewThreads query above; replies to replies are not
# supported. {owner}/{repo} are substituted from the current directory's repo.
gh api "repos/{owner}/{repo}/pulls/<number>/comments/<comment_id>/replies" -f body="<text>"
```

A reply posted this way is an ordinary note/comment inside the thread: the
Review state reads above return it on the next run carrying that forge's
Author field, so a later run can tell its own last reply from a reviewer's
comment after it. Posting a reply changes no resolution state — resolving
stays the reviewer's move.

### Approve

A forge approval is a state change on the MR/PR, separate from any comment.
It never carries the review text: the comment above carries the findings and
the `<!-- peek: <sha> -->` marker; the approval carries the state. A consumer
posts the comment first and approves second, and never approves without the
comment (peek's Step 7 owns that ordering).

```bash
# GitHub: approve. --body is optional for --approve; omit it, the comment
# already carries the text. Success prints `Approved pull request OWNER/REPO#N`.
# With --repo an explicit PR argument is mandatory.
gh pr review <number> --approve

# GitLab: approve at a specific head SHA. No body flag exists. --sha binds
# the approval to the reviewed tip: a mismatch returns 409, which means the
# branch moved — report it, never retry against the new tip. Prints
# `- Approving merge request !N` then `✓ Approved`. Refuses closed/merged MRs
# before the API call.
glab mr approve <iid> --sha <reviewed-tip>
```

Self-approval and refusals, per forge:

- **GitHub** refuses an author approving their own PR, unconditionally:
  `failed to create review: GraphQL: Can not approve your own pull request (addPullRequestReview)`
  (REST: 422 `Review Can not approve your own pull request`). A repeat
  approve by the same login creates a second APPROVED review silently
  (observed, not documented) — read `reviews[]` (Review state; `commit.oid`
  is the reviewed SHA, which `latestReviews` lacks) for an APPROVED entry by
  the caller's login at the reviewed tip before approving (C15).
- **GitLab Free** lets the author approve their own MR — "Prevent approval
  by merge request creator" is a Premium/Ultimate setting — so the
  consumer's own identity check is the only guard. Every ineligible approve
  (author block on licensed tiers, missing permission, re-authentication
  required, already approved) returns the same bare
  `POST .../merge_requests/<iid>/approve: 401 {message: 401 Unauthorized}`;
  the status cannot distinguish the cases (C14). Free-tier approvals never
  block merging and are dropped when new commits land by default.
  `glab mr revoke <iid>` removes the caller's own approval (404 when none
  is held).
- Neither forge gets a "request changes" write from this file. GitLab Free
  has no such state (Premium/Ultimate only, via the
  `mergeRequestRequestChanges` GraphQL mutation, listed reviewers only);
  GitHub's `gh pr review --request-changes` locks the PR until the same
  reviewer re-reviews or the review is dismissed, outliving the session.
  Consumers stay comment-only for that verdict.

## Issues

A forge issue is the ask: the record of a piece of work that lives as long as
the work does, which is where anything that outlives a bd epic belongs
(`skills/using-hyper/SKILL.md`, session-start duties). This section is the
single source for reading and creating one. Consumers — fixing-bugs, opt,
intuition, fact-or-fiction, brainstorming's Provenance line,
finishing-a-development-branch — cite it; none restates a command.

Detection is the idiom above, and the degradation ladder applies with
"issue" in place of "MR/PR": at rung 3 the proposed title and body become
copy-paste text for the user to file by hand, and the consumer records that
no issue was filed.

### Read

```bash
# GitLab: JSON issue object — `iid` (the number callers cite as #N), `title`,
# `description`, `state` (`opened` or `closed`), `web_url`. -F json needs
# glab >= v1.37.0; --jq is native from v1.100.0 (pipe through jq before that).
glab issue view <iid> -F json

# GitHub: `number` (the #N), `title`, `body`, `state` (`OPEN` or `CLOSED`),
# `url`. --json needs gh >= v1.9.0; --jq is native.
gh issue view <number> --json number,title,body,state,url
```

### Create

Whether a finding earns a draft at all is the boy-scout rule
(`prose-style.md`); this section says only how one is filed.

Creating an issue is a write under the rule that opens Write commands: only
after explicit user approval at the consumer's gate. The consumer shows the
exact title and body first; the user approves, declines, or names where the
work is already tracked. A declined draft is dropped, not re-offered.

```bash
# GitLab: title and description together make the call non-interactive — no
# editor, no confirmation prompt (-y is unnecessary but harmless). When stdout
# is not a TTY the issue URL is printed alone.
glab issue create -t "<title>" -d "<body>"

# GitHub: title and body are both required off a TTY; --body-file <path> (or
# `-` for stdin) substitutes for --body on gh >= v1.8.0. Prints the issue URL
# alone. There is no --json on create.
gh issue create --title "<title>" --body "<body>"
```

On both forges the issue number is the last path segment of the printed URL
(`${url##*/}`). Record it as `#<N>` wherever the consumer keeps it.

### Closing keywords

`Closes #<N>` in an MR/PR description closes issue N when the MR/PR merges
into the default branch, on both forges. GitHub also accepts `Fixes` and
`Resolves` and the cross-repo form `owner/repo#N`; GitLab accepts
`group/project#N`. A GitLab project can turn this off — Settings >
Repository > Branch defaults > "Auto-close referenced issues on default
branch" (API `autoclose_referenced_issues`) — and the regex itself is the
instance-level `issue_closing_pattern`. A merge that did not close its issue
is one of those two settings, not a consumer bug: say so, never retry.
finishing-a-development-branch writes the line from the epic's Provenance
and nothing else; when several epics serve one issue, the user reopens it
after the first merge.

## Unverified caveats

Doc-verified against official docs 2026-07-24 (C1-C5), 2026-08-26 (C6-C9;
gh v2.98.0, glab v1.115.0), 2026-09-02 (C10), 2026-09-08 (C11-C16;
approve and identity commands, doc-verified from the gh and glab manuals and
CLI source, no CLI installed on the authoring machine), and 2026-10-06
(C17-C19; the Issues section — glab v1.117.0 `issue create`/`issue view`
help read on the authoring machine, behavior from CLI source; gh from the
manual and source at v2.102.0). Nothing below is runtime-verified. Each line
names what one live run would settle.

| ID | Caveat | Fallback |
|----|--------|----------|
| C1 | `glab mr view` with no argument resolving to the current branch's MR is documented for `mr diff`/`mr issues` but only implied, not confirmed, for `mr view` | Always pass the branch name explicitly instead of relying on no-arg resolution |
| C2 | Legacy `glab mr note -m` vs. the newer `note create` subcommand restructure — backward compat is promised in gitlab-org/cli#8051 but unconfirmed | Try the `note create` form first; on failure retry with the legacy `mr note` form |
| C3 | `glab auth status --hostname <host>` exit-code contract is undocumented | Treat any non-zero exit or error-shaped output as not-authenticated, not just exit code 1 |
| C4 | Exact element shape of `gh pr view`'s `closingIssuesReferences` array (expected: number/title/url) is unconfirmed | Consumers must not hard-code sub-fields beyond `number` and `title` without checking actual output first |
| C5 | `gh pr view --json` does not expose inline review-thread comments, only top-level issue comments | Read threads via the GraphQL reviewThreads query under Review state (GitHub); pr view --json comments stays top-level only |
| C6 | GitLab `/approvals` carries `approved_at` but no SHA — how well a last review point mapped from `approved_at` / `resolved_at` onto commit times survives rebase or force-push is unconfirmed | Consumers mark it "approximate (timestamp-mapped)"; when no current commit predates the newest approval, treat every change as delta and say so. Settled by: approve an MR, rebase and force-push it, re-read `/approvals` and compare `approved_at` against the rewritten commit times |
| C7 | Whether `gh api graphql --paginate` walks the `reviewThreads` connection nested under `pullRequest` (its documented support is for the query's paginated connection with `$endCursor`) is unconfirmed beyond 100 threads | Read the first 100 threads; when `pageInfo.hasNextPage` is true, name the gap in Coverage. Settled by: run the query with `--paginate` against a PR carrying more than 100 review threads and count the nodes returned |
| C8 | Whether `glab api` resolves `:id` from a subdirectory of the repo, and whether `glab mr view --comments` walks every discussion page, are unconfirmed | Run `glab api` from the repo root; read threads via `discussions --paginate`, never via `mr view --comments`. Settled by: from a subdirectory, run `glab api projects/:id` and `glab mr view <iid> --comments -F json` against an MR with more than 20 discussions and compare the count to `discussions --paginate` |
| C9 | `glab mr view --resolved` / `--unresolved` exist only on glab >= v1.88.0; their behavior (error vs silent ignore) on older glab is unconfirmed | Fold resolution per note from `discussions --paginate`; never rely on the filters. Settled by: run `glab mr view <iid> --resolved` on a glab older than v1.88.0 and record whether it errors or ignores the flag |
| C10 | Both thread-reply endpoints are doc-verified, but two operand questions are not: whether the GraphQL `databaseId` on a review-thread comment is the same id GitHub's replies endpoint accepts, and whether GitLab accepts a note into a discussion that was created from an individual (non-thread) comment | GitHub: reply only to a thread's FIRST comment — the docs reject replies to replies; on a rejected reply, never fall back to `gh pr comment --edit-last` (it overwrites the previous reply) — hand the reply text to the user as copy-paste and say which thread it belongs to. GitLab: on a rejected POST, fall back to the top-level comment form and state which form was used. Settled by: post one reply through each form and re-read the thread to confirm the note came back inside it |
| C11 | The two Identity reads above (`gh api user`, `glab api user`) are doc-verified as the authenticated identity but not run; whether a token scoped to one org or host returns the expected login is unconfirmed | Treat empty output or a non-zero exit as identity unknown: the consumer withdraws any action that needs it and says why. Settled by: run each command on an authenticated CLI and compare with the login the forge UI shows |
| C12 | `gh pr review <number> --approve` with no `--body` is doc-verified (body optional for approve) but not run; the only body-required error text the research confirms belongs to the `--request-changes` form (`body cannot be blank for request-changes review`), so whether the approve form can refuse for a missing body, and with what message, is unconfirmed | On any error naming a missing or blank body, report the message verbatim and treat the approval as not submitted — never match on a specific string, and never re-run with a `--body` of your own (peek Step 7: approval failures are reported, never retried). Settled by: one approve on a test PR with no body; if the body proves mandatory, the command above gains a fixed one-line `--body` and this row closes |
| C13 | `glab mr approve <iid> --sha <sha>`: the flag exists in archived <=1.22 source and current docs; whether a mismatch surfaces through glab as a 409 with a readable message is unconfirmed | Report glab's output verbatim; treat any non-zero exit as not-approved and never retry against a new tip. Settled by: approve with a stale `--sha` on a test MR and record the exit code and message |
| C14 | GitLab returns a bare 401 for every ineligible approve, so "already approved" and "not allowed" are indistinguishable by status | Before approving, read `/approvals` (Review state) and withdraw when the caller's login is already listed; on 401, report "not approved — GitLab gives one status for every refusal". Settled by: approve twice on a test MR and record both responses |
| C15 | A repeat `gh pr review --approve` by the same login creating a second APPROVED review is observed, not documented | Before approving, read `reviews[]` (Review state — `commit.oid` is the reviewed SHA; `latestReviews` carries none) and withdraw when the caller's login already shows APPROVED at the reviewed tip. Settled by: approve twice on a test PR and count the reviews |
| C16 | Whether `glab mr approve` accepts the URL and `!iid` argument forms on every installed version is unconfirmed (both are in current source and absent from the manual) | Pass the plain iid (GitLab) or number (GitHub). Settled by: run each with a URL argument on the installed version |
| C17 | `gh issue create --title --body` and `gh issue view --json` are doc- and source-verified (create.go requires both flags off a TTY and prints only the URL) but not run; whether a token scoped to one org changes the printed URL shape is unconfirmed | Take the number from the last path segment of the last stdout line that starts with `http`; on anything else report the output verbatim and treat the issue as not filed. Settled by: one create on a test repo, captured with stdout redirected |
| C18 | `glab issue create -t -d` printing the URL alone when stdout is not a TTY is source-verified (`issueutils.DisplayIssue`, `iostreams/logger.go`) but not run; a TTY prints `#<iid> <title> (<age>)` on the line above the URL | Same fallback as C17: last stdout line starting with `http`. Settled by: one create with stdout redirected to a file |
| C19 | `glab issue view -F json` carrying `iid` is source-verified (client-go `gitlab.Issue`) but not run | Read `.iid`; when absent, parse the number from `web_url`. Settled by: one `glab issue view <iid> -F json` on the installed version |
| C20 | The open-thread and upload commands: `glab mr note create` opening a resolvable thread is from glab v1.140.0's help; GitHub's `subject_type=file` and GitLab's uploads endpoint are from the API docs. None was run | On an error, put the text in the MR/PR description and say no thread was opened. Settled by: one call of each on a test MR/PR |

## Base branch

Use finishing-a-development-branch's base-branch idiom
(`skills/finishing-a-development-branch/SKILL.md`, Step 3): try
`git merge-base HEAD main`, then `git merge-base HEAD master`, then ask the
user. Do not restate the full logic here.
