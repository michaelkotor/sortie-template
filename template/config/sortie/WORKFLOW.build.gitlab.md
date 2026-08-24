---
# Stage 2 of 3 — building, GitLab tracker. See WORKFLOW.build.md for what this stage does;
# the differences here are the tracker block, the credential helper in after_create (a
# GitLab token instead of a GitHub one), and the prompt it dispatches
# (prompts/build.gitlab.md, which opens merge requests with `glab` instead of pull requests
# with `gh`). Selected automatically by scripts/sortie.sh's workflow_for() when
# SORTIE_GIT_PROVIDER=gitlab.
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

  # Dispatching swaps `plan-approved` for `agent-building`. See WORKFLOW.plan.md for why
  # the in-progress label has to appear in both the query and active_states.
  active_states: [plan-approved, agent-building]
  in_progress_state: agent-building
  handoff_state: needs-code-review  # replaces the trigger label, waking the review stage;
                                    # suppressed by `blocked` when the agent skips review
  terminal_states: [agent-done]

  comments:
    on_dispatch: false            # the merge request is the notification
    on_completion: false
    on_failure: true

polling:
  interval_ms: 60000

dispatch:
  default:
    template: ./prompts/build.gitlab.md

hooks:
  # Hooks inherit only SORTIE_*-prefixed variables, so the token arrives as
  # SORTIE_GITLAB_TOKEN. `oauth2` as the credential-helper username is GitLab's documented
  # placeholder for token-based HTTPS auth — the token is what is actually checked, not the
  # username — which keeps the token out of .git/config the same way the GitHub workflow
  # keeps SORTIE_GITHUB_TOKEN out of it: what is stored is a reference to the variable,
  # which git resolves at push time.
  # A full clone, unlike the planning stage: this one branches, pushes, and on a revision
  # pass checks out an existing branch. (On a large repository, point SORTIE_REPO_URL at a
  # local mirror rather than trading this for a shallow clone.)
  after_create: |
    git clone "$SORTIE_REPO_URL" .
    git config user.name  "sortie agent"
    git config user.email "agent@users.noreply.gitlab.com"
    git config credential.helper '!f() { printf "username=oauth2\npassword=%s\n" "$SORTIE_GITLAB_TOKEN"; }; f'

    # Agent context from your working copy that the remote does not have yet. See the same
    # block in WORKFLOW.plan.md — untracked files only, and excluded from git, so seeding
    # can never put config into the merge request this stage opens.
    for f in config/sortie/AUTONOMY.md AGENTS.md; do
      [ -f "$SORTIE_PROJECT_DIR/$f" ] || continue
      git ls-files --error-unmatch "$f" >/dev/null 2>&1 && continue
      mkdir -p "$(dirname "$f")"
      cp "$SORTIE_PROJECT_DIR/$f" "$f"
      grep -qxF "$f" .git/info/exclude 2>/dev/null || printf '%s\n' "$f" >> .git/info/exclude
    done

  # Work on a branch is expected and left alone. A dirty default branch means the agent
  # never branched, so keep the diff for inspection and reset.
  after_run: |
    default=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's#^origin/##')
    [ -n "$default" ] || default=main
    branch=$(git symbolic-ref --short HEAD 2>/dev/null || echo detached)
    if [ "$branch" = "$default" ] && [ -n "$(git status --porcelain -- . ':!.sortie')" ]; then
      git diff > .sortie/unexpected.diff 2>/dev/null || true
      git reset --hard >/dev/null 2>&1 || true
      git clean -fd -e .sortie >/dev/null 2>&1 || true
      echo "warning: agent modified $default without opening a branch" >&2
    fi
  timeout_ms: 120000

agent:
  kind: opencode
  command: opencode
  max_turns: 8                    # implement, verify, fix, push, open the MR
  max_concurrent_agents: 1
  turn_timeout_ms: 1800000        # 30 min
  stall_timeout_ms: 300000
  read_timeout_ms: 120000         # wait for the agent's first event; a cold start can outlast
                                  # the 5s default, which fails as `response_timeout`
  max_sessions: 10                # give up after ten failed runs, not retry forever
  max_retry_backoff_ms: 1800000   # 30 min cap — waits double per failed run, 10s → … → 160s → 320s → … → 30m

opencode:
  dangerously_skip_permissions: true
  model: opencode/deepseek-v4-flash-free  # free OpenCode Zen model; runs without a key
---

The prompt for this stage is `config/sortie/prompts/build.gitlab.md`. This body is the
fallback template and is not used.
