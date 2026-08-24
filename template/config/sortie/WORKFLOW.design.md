---
# A separate track, not stage 0 of the plan → build → review line — system design. Label an
# issue `system-design` and the agent reads it and the code and posts an analysis: what is
# actually being asked, the options, and whether it is worth doing at all. It writes
# nothing, implements nothing, and never starts work on its own — the analysis comes back
# to you labelled `agent-review`, and chaining it into a plan is your call.
#
# This stage runs on the same free OpenCode model (opencode/x-preview-f-free) as every other
# stage, but thinking is the deliverable, so it is told to read more and given long timeouts.
# Building and review run on it too; see WORKFLOW.build.md. It needs no API key or sign-in,
# only `opencode` on PATH alongside `sortie` and `gh`. The cost caps below are the only
# thing between a runaway run and a burned afternoon.
#
# The stages are separate files so each carries its own prompt, hooks, and timeouts — the
# design track reads longer and must leave the tree alone, which is what its hooks enforce.
# Run it with scripts/sortie.sh, which sets $SORTIE_REPO from the git
# remote and gives the stage its own database, workspace root, and port.

tracker:
  kind: github
  api_key: $SORTIE_GITHUB_TOKEN
  project: $SORTIE_REPO

  query_filter: "label:system-design,agent-designing"   # GitHub search: this label or that one

  # Two labels, not one, for the same load-bearing reason as every other stage: the
  # in-progress label must appear in both query_filter and active_states, or reconciliation
  # cancels the worker it just dispatched. See WORKFLOW.plan.md's comments.
  active_states: [system-design, agent-designing]
  in_progress_state: agent-designing
  handoff_state: agent-review     # the analysis is for a human to read
  terminal_states: [agent-done]

  comments:
    on_dispatch: false            # the agent posts its own
    on_completion: false
    on_failure: true              # do tell us when a run dies

polling:
  interval_ms: 60000

dispatch:
  default:
    template: ./prompts/design.md

hooks:
  # Hooks inherit only SORTIE_*-prefixed variables. No git identity and no credential
  # helper: design has nothing to commit, so this process is left with no way to push at
  # all.
  after_create: |
    git clone --depth 1 "$SORTIE_REPO_URL" .

    # The workspace is a clone of the remote, so a file you have written but not pushed is
    # invisible to the agent — including config/sortie/AUTONOMY.md, which the autonomy gate
    # is required to read. Carry those over from the working copy instead of making you
    # commit first. Only files the clone does not track are copied, so nothing overwrites
    # the repository's own version, and each is added to .git/info/exclude so it can never
    # reach a commit or a pull request.
    for f in config/sortie/AUTONOMY.md AGENTS.md; do
      [ -f "$SORTIE_PROJECT_DIR/$f" ] || continue
      git ls-files --error-unmatch "$f" >/dev/null 2>&1 && continue
      mkdir -p "$(dirname "$f")"
      cp "$SORTIE_PROJECT_DIR/$f" "$f"
      grep -qxF "$f" .git/info/exclude 2>/dev/null || printf '%s\n' "$f" >> .git/info/exclude
    done

  # A design run must leave the tree alone. If it did not, keep the diff and reset.
  after_run: |
    if [ -n "$(git status --porcelain -- . ':!.sortie')" ]; then
      git diff > .sortie/unexpected.diff 2>/dev/null || true
      git reset --hard >/dev/null 2>&1 || true
      git clean -fd -e .sortie >/dev/null 2>&1 || true
      echo "warning: agent modified the workspace during a design-only run" >&2
    fi
  timeout_ms: 120000

agent:
  kind: opencode
  command: opencode
  max_turns: 3                    # read widely, then write and post — more than planning's 1
  max_concurrent_agents: 1
  turn_timeout_ms: 3600000        # 1 h — thinking is the deliverable, so it is allowed to be expensive
  stall_timeout_ms: 600000        # 10 min of silence = stalled
  read_timeout_ms: 120000         # wait for the agent's first event; a cold start can outlast
                                  # the 5s default, which fails as `response_timeout`
  max_sessions: 10                # give up after ten failed runs, not retry forever
  max_retry_backoff_ms: 1800000   # 30 min cap — waits double per failed run, 10s → … → 160s → 320s → … → 30m

opencode:
  dangerously_skip_permissions: true
  model: opencode/x-preview-f-free  # free OpenCode model; runs without a key
---

The prompt for this stage is `config/sortie/prompts/design.md`. This body is the fallback
template and is not used.
