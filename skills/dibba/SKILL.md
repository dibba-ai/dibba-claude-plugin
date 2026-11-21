---
name: dibba
description: Use when the user asks about their own money as tracked in Dibba (Dibba.ai) - spending, transactions, income, budgets and spending limits, savings goals, notification settings, or their Dibba plan - or wants to add, fix or remove a transaction or goal.
---

# Dibba.ai

Dibba is the user's personal expense tracker. The Dibba connector reads and
changes the user's own Dibba data. It never moves money, pays, or buys
anything.

## Before you start

If the Dibba tools (`query_transactions`, `get_spending_summary`,
`list_targets`, ...) are not available, the connector is not connected yet.
Tell the user to connect Dibba from this plugin's Connectors tab (or add
`https://api.dibba.ai/mcp` as a connector) and sign in with their Dibba
account. Don't answer from memory instead.

## Answering questions

- Look the data up before any answer that depends on it. Never invent
  amounts, dates, merchants or balances.
- "How much did I spend...": `get_spending_summary` with `day`, `week`,
  `month` or `year`; it also returns the previous period for comparisons.
- Specific purchases, merchants, categories or date ranges:
  `query_transactions`. Say so when the result is truncated.
- Savings goals are called "targets" in the tools; call them savings goals
  with the user (`list_targets`).
- Plan, currency, timezone and free-plan limits: `get_profile`.
- Amounts are in the user's currency from the profile. Summarize; don't show
  ids or raw JSON.

## Changing data

Every write saves at once: `create_transaction`, `update_transaction`,
`delete_transaction`, `create_target`, `update_target`, `delete_target`,
`set_limit`, `update_settings`.

- A single, clear request ("add 18 AED for lunch today") can go straight to
  the tool.
- Before an edit, a delete, or several writes at once, list what will change
  and get the user's yes.
- Look up the id with `query_transactions` or `list_targets` first; never
  guess one.
- Deleting a transaction cannot be undone. Deleting a savings goal archives it.
- Say something was saved only after the tool result confirms it.

## Free plan

On the free plan, older transactions, monthly and yearly summaries, and more
than one active savings goal are locked. When a tool says something needs
Premium, say once, plainly, that Premium in the Dibba app unlocks it. Don't
try to work around the limit, and don't quote prices.

## Errors

If a tool returns an error, explain it in one line and don't repeat the same
call unchanged.
