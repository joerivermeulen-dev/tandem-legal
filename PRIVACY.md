# Tandem privacy notice

17 December 2026 · Desktop version 0.11

Tandem is a private household budgeting application operated by its owner on a personal computer. It does not offer public sign-ups. The owner uses financial records to track spending, reconcile accounts and forecast cash flow.

## Bank connections

The owner chooses which accounts to connect and authorises access at the bank. Tandem uses Enable Banking to request account identifiers, balances and transaction details such as dates, amounts, counterparties and payment descriptions. A scheduled refresh can repeat these requests while permission remains active. The connection is read-only.

The bank and Enable Banking process information to provide the connection. See the bank’s own notice and [Enable Banking’s privacy notice](https://enablebanking.com/privacy/).

## Local records and backups

Tandem stores the ledger, budget, account mappings and history on the computer. Bank session credentials and transactions awaiting import are encrypted locally. The ledger and exported JSON backups contain readable financial information. Backups exclude bank credentials and pending bank feed results.

The owner keeps records until they are removed or the workspace is replaced. Disconnecting a bank revokes the session and clears its pending feed. Saved transactions and mappings remain. To remove all local records, disconnect each bank, clear the workspace and separately remove any remaining database copies, keys, exports and backups.

## Optional assistance

Bank synchronisation does not send records to an AI service. If the owner chooses to share a prompt with OpenAI, it may include selected merchants, amounts, categories, notes and text entered by the owner. Review the prompt before sharing. [OpenAI’s privacy policy](https://openai.com/policies/privacy-policy/) describes its data practices.

## Questions or corrections

Use the private data protection contact registered for Tandem with Enable Banking. Keep financial information, account identifiers and credentials out of public GitHub issues.
