---
name: lapyme-business-reporting
description: Answer La Pyme business and accounting questions when choosing a report source, period, dimensions, measures, filters, or the correct reporting tool matters. Do not use for a simple lookup of one known record.
---

# La Pyme Business Reporting

Choose the smallest reporting path that answers the user's question, state material assumptions, and preserve La Pyme's money and date semantics.

## Route The Question

- Use a `list_*` tool for filtered records and a `get_*` tool for one known record.
- Use `run_report` for totals, grouped analysis, rankings, trends, comparisons, and operational analytics across sales, purchases, payments, commissions, treasury, or inventory.
- Use `get_accounting_report` for income statements, balance sheets, cash flow, contact statements, trial balances, journal entries, summarized journals, account ledgers, and receivables/payables aging (`accounts_receivable` for "quién me debe", `accounts_payable` for "a quién le debo"). Do not use `run_report` for accounting statements.
- Use the named cost-center tools for references.

Use `get_skill("reporting")` for report keys, periods, and interpretation rules.

## Shape Operational Reports

- `run_report` needs a source. Select measures that answer the question and add dimensions only for the requested breakdown; omit dimensions for a total.
- Use dimension `filters` for entities and attributes. Use `resultFilters` for computed measures. Do not put measures in dimension filters.
- Use natural entity references when supported. For product-name text searches, use the catalog's product-name filter instead of treating a partial name as an exact product identifier.
- Use a compact page size and follow `nextCursor` until the requested result set is complete. Do not treat the first page as the full result.
- For custom product or contact fields, read the catalog and use the canonical metafield dimension or an unambiguous visible name.
- For "clientes que dejaron de comprar" or "clientes inactivos", run a `sales` report over the last 12 months grouped by `customer`, filtered with `customerRecency` in `61-90`, `91-180`, and `181+`, and ranked by `total`. `customerRecency` is how long ago the customer's last purchase was, counted from today; it also works as a dimension for the whole distribution.
- For "nuevos vs recurrentes", group `sales` by `customerType`. It classifies each sale by whether it was the customer's first purchase, using their whole history. Sales to the default Consumidor Final are `unidentified` in both dimensions; say so when they are a large share.

## Report Sales Of Several Companies

An account can have several companies (CUITs) that share one catalog. Sales between them are not sales to the market.

- For a sales question about all or several companies ("¿cuánto vendimos entre todas las empresas?"), call `run_report` once with `organizations` set to their slugs from `list_organizations`, instead of `organization`. Group by `company` for one row per company.
- Never add or subtract `run_report` results of several companies. The one call already excludes the sales between them, and some measures cannot be added.
- In the answer, name the companies in `report.account.companies` and the ones in `report.account.missingCompanies`, and state the excluded amount in `report.account.internalSales.totals`.
- A measure in `report.account.unavailableMeasures` is null. Give its reason instead of a number.
- Only sales reports accept `organizations`. If the tool refuses a company, tell the user to authorize it in the connection, or run the report without it and say so.

## Apply Date And Money Semantics

- Interpret periods as calendar days in the company's time zone (Argentina time for Argentina companies) and use `YYYY-MM-DD` dates.
- Money measures use cents unless the field explicitly says otherwise. Computed metrics can contain fractional cents.
- For sales, the default commercial date basis attributes linked credit notes to the original sale date. Use the fiscal date basis for AFIP books, fiscal exports, or voucher-issue-date totals.
- Read the catalog before interpreting percentages, balances, rates, or inventory snapshot measures.
- Do not combine a period preset with explicit start and end dates.

## Handle Accounting Reports

- Start with `income_statement` for revenue, expense, gross-margin, EBITDA, or net-result questions. Use `balance_sheet` for assets, liabilities, and equity at a cutoff, and `cash_flow` for cash movements over a period.
- Use `account_ledger` for movements behind one or more accounts. For one account, pass its id, code, or name. Use the returned options when a visible name is ambiguous. For several accounts, pass their UUIDs in `accountIds` and follow the cursor.
- Use `periodMode` with optional `year` for financial statement columns. Monthly and quarterly columns follow the year. Annual includes the two years before the selected year. The current column ends on today's Argentina date.
- Use `asOfDate` for a point-in-time balance sheet or aging report. Aging `basis` selects due date or document date, and `overdueOnly` restricts the active buckets.
- For `contact_statement`, specify the contact UUID, customer or supplier side, and date range. Read open items at the cutoff with the movement and balance result.
- For income by cost center, pass `groupByCostCenterDimension` (1–3) with a single period.
- Pagination applies to journal entries, summarized journal, and account-ledger rows, not to statement totals.
- `income_statement` lists each account once in `rows`, with its `section`. Accounts with no activity in the period are left out unless `includeZeroBalances` is true; the totals do not change.

If a report is empty, inspect the period, date basis, filters, resolved references, and pagination before concluding that the business value is zero. Present the answer in the user's requested currency and language while keeping the underlying units explicit.

## Present the report

- Ask for the period or cutoff date if the request gives neither. Present the returned results in a table in chat by default.
- If the host can keep pages private until the user shares them, offer a private page with only the returned values. Label it with the company, report period, and generation time in the company's time zone. Tell the user it stays private until they share it. Describe it as a snapshot as of that time.
- If the host supports scheduled tasks that can edit that private page and the user asks to keep it updated, create a task to rerun the report and refresh the same page. A scheduled run loads no skill. Put the page reference, organization slug, exact tool name and arguments, and the period rule in the task prompt. For a rolling period, store how to compute the dates on each run in the company's time zone. Tell the task to preserve the page's access, refresh the reported period and generation time on success, and report failures without replacing the previous results.

## Read-Only Month-End Example

“Usá mi cuenta de La Pyme de Finanzas y la empresa Taller del Sur (`taller-del-sur`) para revisar el cierre de octubre de 2026 en ARS. Consultá el balance y los saldos a cobrar y a pagar al 31 de octubre, el flujo de efectivo de octubre y el mayor de Banco y Caja para ese mes. Solo consultá y resumí.”

1. Use the requested connected account and confirm its company slug with `list_organizations`. Pass `organization: "taller-del-sur"` on each company tool call. Ask the user if the account or company is unclear.
2. Call `get_accounting_report` for `balance_sheet` with `asOfDate: "2026-10-31"`, and for `cash_flow` with `dateFrom: "2026-10-01"` and `dateTo: "2026-10-31"`. Use `reportingCurrency: "ARS"` for both.
3. Use the same cutoff as `asOfDate` for `accounts_receivable` and `accounts_payable`. Report the aging in the company's functional currency. If an item needs follow-up, use `contact_statement` with a verified contact UUID, the customer or supplier side, and the October date range.
4. Resolve the two ledger account UUIDs, then send them in `accountIds` with the October dates and `reportingCurrency: "ARS"`. Follow the cursor. Summarize the period and currencies shown and flag differences for review. Use read tools only.
