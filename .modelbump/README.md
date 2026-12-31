# Read-only ModelBump pilot

[Workflow](../.github/workflows/modelbump.yml) · [Pinned ModelBump revision](https://github.com/cheesejaguar/ModelBump/tree/494f11798d071a6075ae4ac2d1e7c25a35845d99)

The pilot runs on pushes to the integration branch. Once reviewed and merged, maintainers can use **Actions → ModelBump pilot → Run workflow** on main. No pull request events, scheduled runs, write permission, API secrets or artifact uploads are configured. Checkout reads the triggering commit and does not persist credentials. Installation downloads dependencies. Model discovery and evaluation use offline data.

## Read the job summary

- **Application inventory** runs the pinned CLI's scan and plan against the six application files listed in [plan.yml](plan.yml). Those paths also form the checkout allowlist. The catalog includes the bundled OpenRouter snapshot and maps the application's old Claude aliases to dated seed entries. Check provider support before acting on a suggestion. Catalog matches can include cost tables and historical comparisons. For example, changing the GPT-4 substring in scoring could change the weight of old results.
- **Synthetic wiring test** uses the current OpenRouter default and the candidate considered in [migration PR #1](https://github.com/cheesejaguar/subreddit-bias/pull/1). One hand-written batch exercises the [sentiment schema](../packages/llm/src/prompts.ts) with three invented comments. The two hand-written replies are identical. The 1 ms latency, zero tokens and one request per month are placeholders. Ignore the displayed scores, timing, throughput and costs. The expected outcome is **investigate** with zero eligible edits. The client passes a temperature parameter whose support needs confirmation.
- Raw scan, plan, evaluation and HTML files remain on the temporary runner. Keep fixtures public-safe. The Action prints aggregate metrics and model identifiers to the public log and summary. No raw responses or source lines are needed there.

## Reproduce locally

From the repository root with the pinned ModelBump revision installed in an isolated environment, run

```sh
out=$(mktemp -d)
export MODELBUMP_CACHE_DIR="$out/cache"
modelbump scan --offline --config .modelbump/plan.yml --json > "$out/scan.json"
modelbump plan --offline --config .modelbump/plan.yml --report-json "$out/plan.json"
modelbump evaluate --offline --fail-on-regression --report-json "$out/evaluation.json" --html "$out/dashboard.html"
```

Keep this pilot provisional. A separate quality evaluation needs reviewed, representative cases, paired responses cleared for the intended audience, measured usage and a compatibility check on the actual gateway. Require human review for any migration. Remove this workflow and the pilot directory to roll back the integration.
