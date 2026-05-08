# zka-personal-finance

**A personal finance tracker (think Monarch or Mint), but the service running it cannot see your balances, accounts, or transactions.**

## What this is

A library for building personal finance apps where the user gets the dashboards, charts, budgets, and insights, and the company hosting the service sees none of the numbers behind them.

## What is broken today

Every personal finance app is, by design, a surveillance dashboard. To draw your charts, the service needs to see every transaction you have ever had. Most users do not realize they are making that trade. Once they do, the only choice on offer is to stop using the tool.

Families who want to actually understand their money end up choosing between privacy and visibility. That is a false choice.

## How we fix it

Wallet and account connections happen in the user's browser. Numbers are locked on the device before being uploaded. Categorization, budgets, and insights run on the user's machine. The service stores only the locked blobs and the user is the only one with the key.

## Status

In development. Design notes land in `docs/` first.

## Get involved

We are looking for cryptographic engineers and product builders who want personal finance to stop being a surveillance trade. Open an issue, or follow [@morningrevo](https://twitter.com/morningrevo).

## License

Apache License 2.0.
