# Asian Paints: Three-Statement Model and DCF Valuation

An integrated financial model (income statement, balance sheet, cash flow statement) for Asian Paints Ltd, with five years of projections and a discounted cash flow valuation. Built in Excel with live formulas throughout.

- **Company:** Asian Paints Ltd (NSE: ASIANPAINT), consolidated
- **Historical period:** FY2022A to FY2026A (fiscal year ends 31 March)
- **Projection period:** FY2027E to FY2031E, with a five-year fade to FY2036E for the DCF
- **Units:** Rs crore unless stated

![Valuation summary](screenshots/valuation_summary.png)

## Result (base case)

| | Value per share | vs Rs 2,536.7 market price |
|---|---|---|
| DCF, 10-year, perpetuity growth (5.0%) | Rs 764 | -70% |
| DCF, 5-year, exit multiple (25x EBITDA) | Rs 1,976 | -22% |

WACC is 11.8%. Both base cases sit below the market price. A reverse DCF shows the price needs a terminal growth rate of about 10.5% or an exit multiple of about 33x EBITDA, so the market is pricing a longer and stronger growth runway than this model assumes. The 25x exit multiple itself implies perpetual growth of about 9.7%, which is why Method 2 is best read as an upper bound. Treat the output as a range: the sensitivity tables on the DCF sheet show how it moves with WACC, terminal growth and the exit multiple.

The market price comes from a screener.in export whose date was not recorded; refresh it on the DCF sheet before relying on the upside/downside figures.

## Workbook structure

| Sheet | Contents |
|---|---|
| Overview | Project description, sources, methodology, key assumptions, limitations, live integrity checks |
| Valuation_Summary | Headline valuation, conclusion, football-field and financial charts |
| Assumptions | Projection drivers beside the historical ratios they are based on, with a rationale for each |
| Model | Linked income statement, balance sheet and cash flow statement (balance check = 0 in every year) |
| DCF | WACC build, free cash flow, two valuation methods, reverse DCF, sensitivity tables |
| Source_Data | Reported consolidated figures (compiled by screener.in from company filings), recent quarters, market data |

Colour convention: blue = hard-coded input, black = formula, green = link to another sheet, yellow shading = changeable driver.

## Method in brief

- **Statement links:** net income flows to retained earnings and cash flow; depreciation and capex roll net PP&E; working-capital balances (driven by days and % of revenue) feed operating cash flow; closing cash feeds the balance sheet. Interest and other income use opening balances to avoid circular references.
- **Free cash flow:** EBIT x (1 - tax) + depreciation - capex - increase in working capital.
- **Method 1:** ten years of cash flow (five modelled, five faded to the terminal growth rate with FCF margin held at the FY2031E level), then a perpetuity-growth terminal value.
- **Method 2:** five years of cash flow plus an exit EV/EBITDA terminal value.
- **Discounting:** year-end, base date 31-Mar-2026, WACC from CAPM (risk-free 7.2%, beta 0.85, equity risk premium 5.5%) with market-value weights. Value per share is rolled forward at the cost of equity to the price date.

## Key assumptions

Revenue growth of 13% in FY2027E fading to 8% by FY2031E (H1 FY2027 sales grew about 17.5% year on year), EBITDA margin of roughly 19%, capex tapering from 5.5% to 4.5% of revenue, tax rate 26.5%, dividend payout 60%. Each driver has a written rationale on the Assumptions sheet.

## Data sources

- Historical financials: company filings as compiled by screener.in. FY2026 revenue from operations (Rs 35,583.5 crore), net profit (Rs 4,325.4 crore) and dividend (Rs 27.50 per share) agree with the results Asian Paints announced on 29 May 2026.
- Risk-free rate: India 10-year G-Sec yield, about 7.21% on 16 December 2026.
- 52-week price range: Kotak Neo, 19 November 2026.
- Beta and equity risk premium are analyst judgements (see Overview for the reasoning).

## Limitations

- Trade payables are combined with other liabilities, and "other assets" is a residual, because the source data aggregates the balance sheet.
- Model net income is before minority interest and associates, so it is slightly above reported net profit.
- Investments are treated as non-operating and held flat; the other-income yield is volatile.
- Terminal value is a large share of enterprise value; no peer comparables are included.
- Net debt is as at 31-Mar-2026.

## Disclaimer

Educational project based on publicly reported information. It is not investment advice.
