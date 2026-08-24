---
# Stage 3 of 3 — reviewing, GitLab tracker. See WORKFLOW.review.md for what this stage does;
# the differences here are the tracker block, the credential helper in before_run, and the
# prompt it dispatches (prompts/review.gitlab.md, which reviews merge requests with `glab`
# instead of pull requests with `gh`). Selected automatically by scripts/sortie.sh's
# workflow_for() when SORTIE_GIT_PROVIDER=gitlab.
#
# query_filter is empty on purpose — see the longer note in WORKFLOW.plan.gitlab.md.
# `sortie validate` confirms the GitLab tracker owns state filtering itself and rejects an
# explicit `state=`; GitLab's `labels` list parameter is AND-only, so it cannot express
# "this label or that one" the way the GitHub tracker's query_filter does, and is left out
# rather than guessed at.

tracker:
  kind: gitlab
  api_key: $SORTIE_GITLAB_TOKEN
  project: $SORTIE_REPO

  # Left empty, deliberately — see the note below the tracker block.
  query_filter: ""

  # Dispatching swaps `needs-code-review` for `agent-reviewing`. See WORKFLOW.plan.md for
  # why the in-progress label has to appear in both the query and active_states.
  active_states: [needs-code-review, agent-reviewing]
  in_progress_state: agent-reviewing
  handoff_state: agent-review     # applied only on the approving exit
  terminal_states: [agent-done]

  comments:
    on_dispatch: false
    on_completion: false
    on_failure: true

polling:
  interval_ms: 60000

dispatch:
  default:
    template: ./prompts/review.gitlab.md

hooks:
  # A full clone: the reviewer needs history and the base branch to make sense of a diff.
  after_create: |
    git clone "$SORTIE_REPO_URL" .

  # The MR branch is fetched here rather than by the agent, so the credential helper can be
  # removed again before the agent runs. The reviewer therefore has the code but no way to
  # push it — the same shape as the planning stage. `oauth2` as the credential-helper
  # username is GitLab's documented placeholder for token-based HTTPS auth; see the same
  # note in WORKFLOW.build.gitlab.md.
  #
  # A missing branch is not fatal: the agent reports it and stops, which is more useful
  # than a hook failure that retries with backoff.
  before_run: |
    git config credential.helper '!f() { printf "username=oauth2\npassword=%s\n" "$SORTIE_GITLAB_TOKEN"; }; f'
    git fetch origin "sortie/issue-$SORTIE_ISSUE_IDENTIFIER" 2>/dev/null \
      && git checkout -q FETCH_HEAD || echo "warning: no branch sortie/issue-$SORTIE_ISSUE_IDENTIFIER" >&2
    git config --unset credential.helper || true

    # Agent context from your working copy that the remote does not have yet — after the
    # checkout, so the MR branch decides what the code is and only unpushed files are added.
    # See the same block in WORKFLOW.plan.md.
    for f in config/sortie/AUTONOMY.md AGENTS.md; do
      [ -f "$SORTIE_PROJECT_DIR/$f" ] || continue
      git ls-files --error-unmatch "$f" >/dev/null 2>&1 && continue
      mkdir -p "$(dirname "$f")"
      cp "$SORTIE_PROJECT_DIR/$f" "$f"
      grep -qxF "$f" .git/info/exclude 2>/dev/null || printf '%s\n' "$f" >> .git/info/exclude
    done

  after_run: |
    if [ -n "$(git status --porcelain -- . ':!.sortie')" ]; then
      git diff > .sortie/unexpected.diff 2>/dev/null || true
      git reset --hard >/dev/null 2>&1 || true
      git clean -fd -e .sortie >/dev/null 2>&1 || true
      echo "warning: agent modified the workspace during a review-only run" >&2
    fi
  timeout_ms: 300000

agent:
  kind: opencode
  command: opencode
  max_turns: 8                    # verify, judge, post, route the label — no inner turn budget, so 8 not 1
  max_concurrent_agents: 1
  turn_timeout_ms: 1800000
  stall_timeout_ms: 300000
  read_timeout_ms: 120000         # wait for the agent's first event; a cold start can outlast
                                  # the 5s default, which fails as `response_timeout`
  max_sessions: 10                # give up after ten failed runs, not retry forever
  max_retry_backoff_ms: 1800000   # 30 min cap — waits double per failed run, 10s → … → 160s → 320s → … → 30m

opencode:
  dangerously_skip_permissions: true
  model: opencode/deepseek-v4-flash-free  # same free model as the build stage it judges
---

The prompt for this stage is `config/sortie/prompts/review.gitlab.md`. This body is the
fallback template and is not used.
