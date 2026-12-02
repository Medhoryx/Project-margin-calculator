# Medhoryx Project Margin Calculator

Free, offline project pricing calculator for freelancers and independent software professionals. Estimate cost, contingency, target quote, profit and margin without creating an account.

## Quick start
1. Download this repository (Code → Download ZIP).
2. Extract the ZIP and open `index.html` in a current browser.
3. Replace the example inputs with your own estimates. Optionally enter a proposed quote to compare actual margin with your target.
4. Print the estimate if needed.

No installation, network calls, dependencies, accounts or persistent storage. Currency selection only changes formatting. The optional product link opens Gumroad separately. Do not enter confidential data on external sites.

## Formula
- Base cost = hours × internal hourly cost + other costs
- Estimated cost = base cost × (1 + contingency / 100)
- Target quote = estimated cost / (1 − target margin / 100), rounded up to two decimal places
- Profit = evaluated quote − estimated cost
- Margin = profit / evaluated quote × 100 (undefined when quote is zero)

Example: 40 hours at $25, $100 other costs, 10% contingency and 30% target margin → estimated cost $1,210, recommended quote $1,728.58.

Planning aid only; estimates exclude tax and fees unless explicitly included. Not accounting or tax advice.

## Need more than pricing estimates?
[Tech Business OS Pro](https://balajibusiness1.gumroad.com/l/rymqdi?utm_source=github&utm_medium=referral&utm_campaign=margin_calculator) provides client, project, expense and payment tracking, pricing scenarios and cash-flow views. Sold separately under its own single-user license. No premium source code is included here.

## License
MIT, for this free calculator only. See LICENSE. The premium application is not covered by this license.

Medhoryx — Intelligence. Evolved.
