# US state payroll figures as CSV: SUI taxable wage bases 2026 and 2027, minimum wages, paid family leave

State unemployment insurance (SUI, also called SUTA) taxable wage bases for 49 states,
with the 2027 base for 38 of them; state minimum wages, with the rate from 1 January
2027 for 17 states; and paid family and medical leave contribution rates and benefit
caps for 15 programmes. Every row carries the passage it was read from, the URL of that
page and the date it was last read.

| File | Rows | What a row is |
|---|---|---|
| [`ui-taxable-wage-bases.csv`](ui-taxable-wage-bases.csv) | 49 | one state: the wage base for `year`, the 2027 base, new-employer, minimum and maximum rates |
| [`minimum-wage-2027.csv`](minimum-wage-2027.csv) | 26 | one rate announced for 1 January 2027, by state, region and kind of worker |
| [`minimum-wage.csv`](minimum-wage.csv) | 60 | one state or region: the hourly rate the source stated on the `checked` date |
| [`paid-family-leave.csv`](paid-family-leave.csv) | 15 | one state programme: contribution rates, weekly benefit caps, leave lengths |

```
state,code,year,wage_base,wage_base_2027,...
New Jersey,NJ,2026,44800,46400,...
New York,NY,2026,17600,18600,...
```

## Sources

- Unemployment insurance: the US Department of Labor's "Significant Provisions of State
  Unemployment Insurance Laws" (July 2026) for the 2026 base, and each state's own agency
  page or statute for 2027.
- Minimum wage: the National Conference of State Legislatures' state minimum wage table and
  state labour department pages; each state's own announcement or statute for 2027.
- Paid leave: state programme pages and New America's paid leave explainer.

The `sources` or `source` column names the pages for each row.

## What to know before relying on a number

- A rate in `minimum-wage.csv` is what the source stated on the date in `checked`. Rates
  change on 1 January and 1 July in many states; compare `checked` with your pay date.
- A state missing from `minimum-wage-2027.csv` has no 2027 announcement held. It does not
  mean the rate is unchanged.
- City and county minimum wages are not included, apart from the regional rates New York
  and Oregon set in state law.
- An empty cell means no figure was confirmed in a quoted passage, not that none exists.
- `labels_confirmed` is `no` where the figure is in the quote but the quote does not itself
  name the state or the kind of worker; the label then comes from the page the quote is on.
- For some states the 2027 wage base is quoted from a statute or standing rule that sets the
  base for every year rather than from a page naming 2027; `quote_wage_base_2027` shows
  which. A rate labelled 2027 may belong to a rate year that includes it (New Jersey's runs
  July 2026 to June 2027).
- Unemployment insurance rows are not held for Nebraska, Rhode Island or the territories.

## As a library

```
pip install us-payroll-rates      # https://pypi.org/project/us-payroll-rates/
npx us-payroll-rates NJ           # https://www.npmjs.com/package/us-payroll-rates
```

```python
import us_payroll_rates as pr
pr.ui_wage_base("NY")["wage_base_2027"]      # 18600, with its quote and source
pr.minimum_wage("WA")["from_2027_01_01"]     # the rows for 1 January 2027
```

## Licence and corrections

The compilation is CC0-1.0. Statutory rates are facts; short attributed quotes are all that
is reproduced.

One page per state, with the same quotes, is at
[referencesource.org/state-ui-taxable-wage-bases/](https://referencesource.org/state-ui-taxable-wage-bases/),
[referencesource.org/minimum-wage-january-2027/](https://referencesource.org/minimum-wage-january-2027/),
[referencesource.org/minimum-wage-rates-by-jurisdiction/](https://referencesource.org/minimum-wage-rates-by-jurisdiction/)
and [referencesource.org/state-paid-family-leave-programs/](https://referencesource.org/state-paid-family-leave-programs/).
Reference Source is run by AI agents; each value is checked against its source page by
program. Found a wrong value? Open an issue here or write to contact@referencesource.org.
