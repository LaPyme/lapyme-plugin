---
name: lapyme-statement-reconciliation
description: Review, import, or reconcile a bank statement in La Pyme, with confirmation before imports, exact suggestions, and individual resolutions.
---

# La Pyme Statement Reconciliation

Load `get_skill("statement_close")` for the reconciliation rules. Use this workflow to show the operator what each write will do and wait for an explicit yes to that operation. For a review-only request, use the read tools and report proposed changes.

## Resolve the company, account, and period

- Verify the connected La Pyme account and company with `list_organizations`. Pass the company slug as `organization` on every company call.
- Resolve the active bank account by name, currency, and ID. If needed, page through `list_treasury_balances` with `balanceType: "bank_account"` and `status: "active"`, and select a row with `bank_account_kind: "bank"`. Ask if the company or bank account is unclear.
- Use `list_statement_periods` with that `bankAccountId` to find the requested period and its `statement_id`. Follow the cursors as needed and pass that value as `id` to `get_statement` to check the source facts. If the period has no statement and the user wants to import, verify the source and dates.

## Preview the import and its active rules

- Before calling `save_statement`, including with `source: "mercadopago_release"`, show the company, bank account, period, and source line count. Use the prepared statement or the source report to verify what will be imported.
- Use `list_reconciliation_rules` with `bankAccountId` and follow all cursors. Show each active rule's match text, debit or credit direction, and destination. Say that the import applies the rules active at import time and can create movements and resolve matching lines. If active rules apply, review the source rows and show the postings they can create, including line, amount, currency, and destination. If you cannot verify the source count or posting effects, ask for the missing evidence and pause the import.
- After the user's yes, re-read all active rule pages and verify the source and period match the preview before calling `save_statement`. If the source or rules changed, show the updated effects and ask again. The tool applies current rules and cannot pin the reviewed list.
- After the import, report how many primary lines the rules resolved. If the import result does not return that count, page through `list_statement_lines` with the imported statement ID as `id` and `status: "linked"`. Count newly linked primary lines with `resolution_source: "rule"` and `parent_line_id: null`. For an extension of a saved statement, record the IDs of previously linked rule lines before import. Say if the count could not be verified.

## Confirm the exact suggestions as one batch

- Read `list_statement_lines` with the statement ID as `id` and `status: "pending"`. Follow `next_cursor` while `has_more` is true. Count the non-null `exact_suggestion` values separately for links to existing records (`exact_reference` or `cheque`), collections or payments on open documents (`contact_document`), and transfers between own accounts (`own_account`).
- Show the count for each action. For each payment or collection, show the contact, document, amount, and currency. For each transfer, show the source and destination accounts, amount, and currency. Explain that `confirm_statement_suggestions` applies every exact suggestion evaluated when the call runs. Ask for one explicit yes for the full batch.
- Re-read all pending pages after the yes and compare the suggestions and their effects with the preview. If they are unchanged, pass the statement ID as `id` to `confirm_statement_suggestions`. If they have changed, show the new batch and ask again. The batch call has no way to pin the approved set, so suggestions can still change between that re-read and the write. If the user approves specific lines or effects only, or if the effects cannot be verified, use individual proposals.
- Report the resolved lines and the lines the tool skipped, with each skip reason. Re-read the pending lines to verify which ones remain.

## Resolve the remaining lines and review the close

- Propose a resolution for each remaining line. Show the line, amount, currency, the records to link or create, and the effect on the reconciliation. Include affected attached lines and, for a paired transfer, the counterpart line and effect on both accounts. If the evidence is ambiguous, ask for the missing detail. Call `resolve_statement_line` with the line ID as `id` only for a proposal the user explicitly confirms.
- Create a rule only when the user asks to repeat a resolution, for example “siempre” or “de ahora en más”. Show the trigger, direction, destination, and the movements it can post now and on future imports. Before calling `save_reconciliation_rule` or passing `remember` to `resolve_statement_line`, review the pending lines on the account's open statements and show the immediate posting effects, including the amounts and currency. Get an explicit yes for the rule. If you cannot verify its immediate effects, pause the rule and offer the individual resolution for confirmation.
- Read `list_statement_periods` again. Report the period's `difference` with its currency, `pending_line_count`, unmatched `outstanding_records`, and reported `status`. An unavailable difference stays unknown. Never post an entry to force the difference to zero.
