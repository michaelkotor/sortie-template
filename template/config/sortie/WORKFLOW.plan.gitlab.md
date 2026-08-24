---
# Stage 1 of 3 — planning, GitLab tracker. The GitHub version is WORKFLOW.plan.md; read its
# comments first, since everything here is identical except the tracker block and the
# credential-free git clone below — this file exists only because tracker.kind and
# query_filter differ in shape between the two trackers, not just in value, and the prompt
# it dispatches (prompts/plan.gitlab.md) talks to `glab`, not `gh`. Selected automatically
# by scripts/sortie.sh's workflow_for() when SORTIE_GIT_PROVIDER=gitlab.
#
# query_filter is empty on purpose: `sortie validate` rejects `state=...` here as "owned by
# the adapter and cannot be overridden", which confirms the GitLab tracker keeps its own
# open/state and (almost certainly) active_states filtering internally rather than reading
# it from query_filter — unlike the GitHub tracker, whose `label:x,y` syntax is sortie's own
# OR-DSL translated into a GitHub search query. That path does not exist for GitLab anyway:
# GitLab's issues-list `labels` parameter is AND-only (an issue must carry every listed
# label), so a literal `labels: "agent-plan,agent-planning"` would ask for issues carrying
# both trigger and in-progress labels at once, which no issue legitimately does, and the
# poll would silently return nothing. `sortie validate` does accept `labels=...` as a
# recognized key, which leaves open whether the adapter also merges it into its own
# state-derived query — untested here for lack of a live GitLab project. If polling turns
# out to need it for performance on a large project, verify what that combination actually
# fetches with `sortie --dry-run` before adding it back.

tracker:
  kind: gitlab
  api_key: $SORTIE_GITLAB_TOKEN
  project: $SORTIE_REPO

  # Left empty, deliberately — see the note below the tracker block.
  query_filter: ""

  # GitLab has no workflow states either, so Sortie maps states onto labels here the same
  # way it does for GitHub — see the active_states/in_progress_state/query_filter comment
  # in WORKFLOW.plan.md, which applies unchanged.
  active_states: [agent-plan, agent-planning]
  in_progress_state: agent-planning
  handoff_state: agent-review     # replaces the trigger label when the plan needs a human;
                                  # suppressed by a `blocked` status when it self-approves
  terminal_states: [agent-done]

  comments:
    on_dispatch: false            # the agent posts its own
    on_completion: false
    on_failure: true              # do tell us when a run dies

polling:
  interval_ms: 60000

dispatch:
  default:
    template: ./prompts/plan.gitlab.md

hooks:
  # Hooks inherit only SORTIE_*-prefixed variables. No git identity and no credential
  # helper here, unlike the build stage: planning has nothing to commit, so this process is
  # left with no way to push at all. Cloning over HTTPS needs no token either way — the
  # project's visibility to this token is what matters, not the clone itself.
  after_create: |
    git clone --depth 1 "$SORTIE_REPO_URL" .

    # The workspace is a clone of the remote, so a file you have written but not pushed is
    # invisible to the agent — including config/sortie/AUTONOMY.md, which the autonomy gate
    # is required to read. Carry those over from the working copy instead of making you
    # commit first. Only files the clone does not track are copied, so nothing overwrites
    # the repository's own version, and each is added to .git/info/exclude so it can never
    # reach a commit or a merge request.
    for f in config/sortie/AUTONOMY.md AGENTS.md; do
      [ -f "$SORTIE_PROJECT_DIR/$f" ] || continue
      git ls-files --error-unmatch "$f" >/dev/null 2>&1 && continue
      mkdir -p "$(dirname "$f")"
      cp "$SORTIE_PROJECT_DIR/$f" "$f"
      grep -qxF "$f" .git/info/exclude 2>/dev/null || printf '%s\n' "$f" >> .git/info/exclude
    done

  # A planning run must leave the tree alone. If it did not, keep the diff and reset.
  after_run: |
    if [ -n "$(git status --porcelain -- . ':!.sortie')" ]; then
      git diff > .sortie/unexpected.diff 2>/dev/null || true
      git reset --hard >/dev/null 2>&1 || true
      git clean -fd -e .sortie >/dev/null 2>&1 || true
      echo "warning: agent modified the workspace during a plan-only run" >&2
    fi
  timeout_ms: 120000

agent:
  kind: claude-code
  command: claude
  max_turns: 1                    # read, plan, comment, stop
  max_concurrent_agents: 1
  turn_timeout_ms: 1800000        # 30 min
  stall_timeout_ms: 300000        # 5 min of silence = stalled
  read_timeout_ms: 120000         # wait for the agent's first event; a cold start can outlast
                                  # the 5s default, which fails as `response_timeout`
  max_sessions: 10                # give up after ten failed runs, not retry forever
  max_retry_backoff_ms: 1800000   # 30 min cap — waits double per failed run, 10s → … → 160s → 320s → … → 30m

claude-code:
  permission_mode: bypassPermissions  # required headless; the workspace is disposable
  model: claude-sonnet-5              # planning is the part worth the better model
  max_turns: 60                       # Claude Code's own internal turn budget
---

The prompt for this stage is `config/sortie/prompts/plan.gitlab.md`. This body is the
fallback template and is not used.
