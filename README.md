# ReelTrials for AI assistants

Compare Instagram Trial Reels using snapshots from your own Insights, identify promising ideas to test again, and design a seven-day experiment. The public tools are free and require no account.

**Try it:** Compare two hook variants at 24 hours. The control has 1,200 views and the variant has 1,560. The expected result is 360 additional views, or 30% observed lift. Measurements at different ages return no lift estimate.

## Connect

In a remote MCP client, add `https://reeltrials.com/api/mcp` using Streamable HTTP. Cursor accepts this configuration in its MCP settings:

```json
{"mcpServers":{"reeltrials":{"url":"https://reeltrials.com/api/mcp"}}}
```

In Claude Code, run `/plugin marketplace add MrRoboTaxi/reeltrials-agent`, then `/plugin install reeltrials@reeltrials-tools`.

## Tools

| Tool | Result |
| --- | --- |
| analyze_instagram | Sample views and weighted shares per reached account |
| analyze_trial_reels | Median and leading Reels within each measurement age |
| compare_reels | Absolute and relative view differences at equal ages |
| find_reel_opportunities | Retest candidates ranked by shares per reach |
| diagnose_reach | Change in reach per post and posting frequency |
| create_trial_plan | One-variable, seven-day experiment brief |

The optional workspace integration supports scoped access to history, measurements and approved scheduling. The public plugin does not connect an Instagram account. [Setup](https://reeltrials.com/mcp) · [Privacy](https://reeltrials.com/privacy) · [Support](https://reeltrials.com/contact)
