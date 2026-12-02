# Medhoryx Project Margin Calculator

**A free, offline project pricing and profit margin calculator for freelancers, developers, consultants and small businesses.** Estimate the cost of a project, choose a target profit margin and check whether a proposed client quote will cover your costs.

[Download v1.0.0 (ZIP)](https://github.com/Medhoryx/Project-margin-calculator/archive/refs/tags/v1.0.0.zip) · [Release notes](https://github.com/Medhoryx/Project-margin-calculator/releases/tag/v1.0.0) · [Report a bug or suggest an improvement](https://github.com/Medhoryx/Project-margin-calculator/issues/new/choose)

Free • MIT licensed • No account • No installation • No dependencies

## What can you calculate?

- Total project cost, including estimated labor, additional costs and contingency.
- Recommended minimum client quote based on your target profit margin.
- Expected profit and actual margin at a proposed client quote.
- Printable estimates in USD, INR, EUR or GBP formatting.

## Get started in under a minute

1. [Download the stable version](https://github.com/Medhoryx/Project-margin-calculator/archive/refs/tags/v1.0.0.zip).
2. Extract the ZIP and open `index.html` in a current browser.
3. Enter estimated hours, your internal hourly cost, other costs, contingency and target margin.
4. Optionally enter a proposed client quote to see the resulting profit and margin. Use **Print estimate** to print or save via your browser's PDF option.

You can use the calculator offline after downloading it. Currency selection changes display formatting only; it does not convert exchange rates.

## Worked example: a freelance software project

| Input | Example |
|---|---:|
| Estimated hours | 40 |
| Internal hourly cost | $25 |
| Other project costs | $100 |
| Contingency | 10% |
| Target profit margin | 30% |

| Result | Amount |
|---|---:|
| Estimated total cost | $1,210.00 |
| Recommended minimum quote | $1,728.58 |
| Expected profit at recommended quote | $518.58 |
| Expected margin | 30.00% (rounded) |

If the client offers $1,500 instead, the estimated profit falls to $290 and the margin to 19.33%. This is why checking margin before agreeing to a quote matters.

## Free calculator vs. Tech Business OS Pro

The free calculator is a complete standalone pricing utility. If you need to manage multiple projects and day-to-day business records, our separate paid product may be useful.

| Capability | Free calculator | Tech Business OS Pro |
|---|---|---|
| Project cost and pricing estimates | Yes | Yes |
| Client and project records | — | Yes |
| Expense and payment tracking | — | Yes |
| Cash-flow and receivables views | — | Yes |
| Data imports and backup exports | — | Yes |
| Price | Free | $9.99 one-time at time of writing |

[Explore Tech Business OS Pro on Gumroad](https://balajibusiness1.gumroad.com/l/rymqdi?utm_source=github&utm_medium=referral&utm_campaign=margin_calculator&utm_content=readme) — a separate local-first desktop-browser application for one operator, with its own single-user licence. No live cloud sync or team collaboration. Check the listing for current pricing, compatibility and limitations.

## How the calculator works

- Base cost = hours × internal hourly cost + other costs
- Estimated cost = base cost × (1 + contingency / 100)
- Target quote = estimated cost / (1 − target margin / 100), rounded up to two decimal places
- Profit = evaluated quote − estimated cost
- Margin = profit / evaluated quote × 100 (undefined when the quote is zero)

Profit margin is a percentage of revenue, not a markup on costs. This is a planning aid, not accounting or tax advice. Estimates exclude taxes and fees unless you include them in your costs. Verify figures before agreeing to a commercial quote.

## Privacy and limitations

The calculator itself has no network calls, account, analytics or persistent storage. Entered values are not transmitted. The optional Gumroad link opens an external website separately. The calculator does not save projects between sessions; print your estimate if you need a record. Avoid sharing confidential client information in public issues.

## Feedback and contributions

Found an issue or have a useful idea? [Open a GitHub issue](https://github.com/Medhoryx/Project-margin-calculator/issues/new/choose) with fictional example inputs and your browser version. If the tool helps you, consider starring the repository or sharing it with someone who needs to price a project.

## License

[MIT](LICENSE), for this free calculator only. Tech Business OS Pro is sold separately and is not covered by this license. No premium source code is included in this repository.

**Medhoryx — Intelligence. Evolved.**
