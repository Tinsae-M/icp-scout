# ICP Scout

A [Claude Code](https://claude.com/claude-code) skill that qualifies B2B companies before outreach.

![ICP Scout scores a list of companies against your ICP and buying signals](assets/banner.png)

Give it a list of companies and it will:

1. **Research each company:** checks the website, careers page, public LinkedIn page and recent news, and keeps the source for every fact.
2. **Score fit against your ICP:** marks each criterion Match, Partial, No or Unknown, and explains why in one line.
3. **Find buying signals and tier the list:** hiring for sales or growth, funding, market expansion, new leadership, weighted by how recent they are. Every company lands in tier A, B, C or Excluded, with a first message angle tied to a real signal.

No paid data tools. No API keys. Public sources only, and every result comes with the sources behind it.

## Why this exists

Most outbound starts with a list, and someone spends hours checking each company by hand: Is it the right size? The right market? Is anything happening there right now that makes this a good moment to reach out?

Paid enrichment tools give you data, not judgment. This skill is the qualification process I run by hand for B2B outbound, turned into a repeatable system. It does the research and shows its reasoning, so a person makes the final call faster.

## Requirements

- [Claude Code](https://claude.com/claude-code) (uses its built in web search)
- A Claude account with access to Claude Code, which may need a paid plan. The skill itself is free under the MIT licence.
- A CSV of companies with `company` and `website` columns

## Install

```bash
git clone https://github.com/Tinsae-M/icp-scout.git ~/.claude/skills/icp-scout
```

Already installed? Get the latest version with:

```bash
cd ~/.claude/skills/icp-scout && git pull
```

That's it. Restart Claude Code and `/icp-scout` is available as a slash command.

## Usage

In Claude Code:

```
/icp-scout
```

Then paste the path to your company list when asked. The skill will:

1. Ask whether to use the example ICP or describe your own
2. Research each company
3. Score fit and buying signals
4. Save `results.csv` next to your list, in `icp_scout_out/`
5. Summarize the tiers, the 3 strongest accounts, and anything that needs a human decision

## How the scoring works

**Fit.** Each ICP criterion earns 2 points for Match, 1 for Partial and 0 for No or Unknown. Fit is the share of points earned. Unknown is a real answer: a missing fact stays missing instead of being guessed, so scores stay honest. Some criteria are required, such as being B2B or the right size: a No on any of them caps the company at tier C, however well it scores elsewhere.

**Signals.** Each buying signal has a weight: hiring for sales or growth, funding and market expansion count 3; a new growth leader, product launch or licence approval counts 2; a new partnership, founder activity and event presence count 1; layoffs count minus 3. Signals from the last 6 months count fully, 6 to 12 months count half, and older ones are ignored. A signal with no date counts half and is flagged for a person to check.

**Tiers.** A tier needs 80% fit, a signal score of 4 or more, and confirmed evidence for every required criterion: an `Unknown` on a required criterion rules out A tier and flags the company for review. A tier accounts are always flagged for a human to review before any outreach.

Edit `templates/icp.md` and `templates/signals.md` to match your market, or describe your ICP when asked and it's saved as `my-icp.md` next to your list.

## Not using Claude Code?

Copy [`prompt.md`](prompt.md) into Claude, ChatGPT or any assistant that can search the web, then paste your ICP and company list underneath. Check its sources before you use the results.

## Repo structure

```
icp-scout/
├── SKILL.md            # the skill prompt Claude Code reads
├── prompt.md           # the same instructions for any assistant
├── templates/
│   ├── icp.md          # your ideal customer profile
│   └── signals.md      # buying signals, weights and recency rules
├── examples/
│   ├── input.csv       # sample company list
│   └── results.csv     # sample output
└── README.md
```

## License

MIT. See [LICENSE](LICENSE).

Built by [Tinsae M.](https://github.com/Tinsae-M), Growth and Marketing Operations.
