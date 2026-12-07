# ReelTrials for AI assistants

Compare Instagram Trial Reels using snapshots from your own Insights, identify promising ideas to test again, and design a seven-day experiment. The public tools are free and require no account.

**Try it:** Compare two hook variants at 24 hours. The control has 1,200 views and the variant has 1,560. The expected result is 360 additional views, or 30% observed lift. Measurements at different ages return no lift estimate.

## Connect

In a remote MCP client, add `https://reeltrials.com/api/mcp` using Streamable HTTP. Cursor accepts this configuration in its MCP settings:

```json
{"mcpServers":{"reeltrials":{"url":"https://reeltrials.com/api/mcp"}}}
```

Connect Codex directly with `codex mcp add reeltrials --url https://reeltrials.com/api/mcp`, or Claude Code with `claude mcp add --transport http reeltrials https://reeltrials.com/api/mcp`. Both use the public server without a directory installation.

To install the bundled testing skill in Claude Code, run `/plugin marketplace add MrRoboTaxi/reeltrials-agent`, then `/plugin install reeltrials@reeltrials-tools`.

## Tools

| Tool | Result |
| --- | --- |
| analyze_instagram | Sample views and weighted shares per reached account |
| analyze_trial_reels | Median and leading Reels within each measurement age |
| compare_reels | Absolute and relative view differences at equal ages |
| find_reel_opportunities | Retest candidates ranked by shares per reach |
| diagnose_reach | Change in reach per post and posting frequency |
| create_trial_plan | One-variable, seven-day experiment brief |

To connect a workspace in Codex, create a scoped token in Connected AI apps, keep it in the environment variable `REELTRIALS_API_TOKEN`, and run:

```sh
codex mcp add reeltrials-workspace --url https://reeltrials.com/api/mcp/workspace --bearer-token-env-var REELTRIALS_API_TOKEN
```

A workspace connection includes the public tools. Use `read_workspace_capabilities` for the connected account, `read_trial_history` and `read_reel_observations` for measurements, and `list_reel_approvals` then `review_reel_revision` to retrieve a current approval and ETag. For an owner token with scheduling access, `publish_trial_reel` schedules the confirmed revision. Reuse its idempotency key for retries and track the receipt with `read_reel_schedule`.
 The public plugin does not connect an Instagram account. [Setup](https://reeltrials.com/mcp) · [Privacy](https://reeltrials.com/privacy) · [Support](https://reeltrials.com/contact)
