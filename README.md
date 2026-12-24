# Short-Term Rental & Property Yield ROI Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made for](https://img.shields.io/badge/for-STR%20hosts%20%7C%20property%20investors-blue.svg)](#who-this-is-for)

Free, open-source CSV templates and Markdown checklists for **global short-term rental hosts, co-hosts and property investors**. They cover the numbers and the routines behind a rental: estimating yield, cap rate and cash-on-cash ROI, planning for seasonal swings in nightly rate and occupancy, checking a property before you buy or lease it, and running consistent guest turnovers.

No sign-up, no email gate, no region-specific assumptions. Works with any booking platform, property type or management setup. The CSV example columns are labelled USD only to make the sample data clear; use your own currency, but keep one currency throughout.

## Contents

- [Who this is for](#who-this-is-for)
- [What's included](#whats-included)
- [Quick start](#quick-start)
- [The property decision workflow](#the-property-decision-workflow)
- [Key formulas](#key-formulas)
- [How to use these well](#how-to-use-these-well)
- [Contributing](#contributing)
- [License](#license)

## Who this is for

- Short-term rental hosts comparing properties or checking how an existing listing performs
- Property investors weighing a short-term rental against a long-term lease
- Co-hosts and small property managers preparing numbers for owners
- Anyone setting up repeatable cleaning, turnover and maintenance routines

## What's included

| File | Use it when… | Time to complete |
|---|---|---|
| [`templates/str-yield-and-cash-on-cash-roi.csv`](templates/str-yield-and-cash-on-cash-roi.csv) | You want to compare properties on cash invested, revenue, NOI, cash flow, gross yield, cap rate and cash-on-cash ROI | 30–60 min |
| [`templates/seasonal-occupancy-and-adr-planner.csv`](templates/seasonal-occupancy-and-adr-planner.csv) | You want a month-by-month view of nightly rate, occupancy, booked nights and net monthly revenue | 30–45 min |
| [`checklists/str-property-due-diligence-checklist.md`](checklists/str-property-due-diligence-checklist.md) | Before you buy, lease or list: rules and zoning, building/HOA/strata rules, demand and seasonality, setup budget, insurance and tax | 1–2 hours, plus research time |
| [`checklists/guest-turnover-and-operations-sop.md`](checklists/guest-turnover-and-operations-sop.md) | Setting up repeatable pre-arrival, cleaning, restocking, maintenance and guest messaging routines | 1–2 hours to adapt |

All rows in the CSV templates are **example data** and are labelled as such. Replace them with your own numbers.

## Quick start

```bash
git clone https://github.com/1297ABY5/str-property-yield-roi-kit.git
cd str-property-yield-roi-kit
```

Or open any file above and click **Raw** to copy it. The CSVs open in Excel, Google Sheets, LibreOffice or Numbers.

1. **Check the property** with the [STR property due diligence checklist](checklists/str-property-due-diligence-checklist.md) before committing money.
2. **Model the year** month by month in the [seasonal occupancy and ADR planner](templates/seasonal-occupancy-and-adr-planner.csv). Use the annual totals to sanity-check the average nightly rate and occupancy you use next.
3. **Compare returns** with the [STR yield and cash-on-cash ROI template](templates/str-yield-and-cash-on-cash-roi.csv).
4. **Run operations** with the [guest turnover and operations SOP](checklists/guest-turnover-and-operations-sop.md).
5. Replace every placeholder in `[square brackets]` with real details and delete any section that doesn't apply.

## The property decision workflow

```
 Rules, building & demand due diligence ──► Seasonal ADR & occupancy plan ──► Yield, cap rate & cash-on-cash ROI ──► Buy / lease / pass decision ──► Turnover & operations SOP
```

## Key formulas

**STR yield and cash-on-cash ROI template**

| Column | Formula used in the example rows |
|---|---|
| Total Cash Invested | Purchase Price × Down Payment % + Furnishing/Setup Cost |
| Gross Annual Revenue | Avg Nightly Rate × 365 × Occupancy % |
| Annual NOI | Gross Annual Revenue − Platform/Mgmt/Cleaning/Opex Costs |
| Annual Cash Flow | Annual NOI − Annual Debt Service |
| Gross Yield % | Gross Annual Revenue ÷ Purchase Price |
| Cap Rate % | Annual NOI ÷ Purchase Price |
| Cash-on-Cash ROI % | Annual Cash Flow ÷ Total Cash Invested |

**Seasonal occupancy and ADR planner**

| Column | Formula used in the example rows |
|---|---|
| Booked Nights | Days in Month × Occupancy % |
| Gross Revenue | Booked Nights × Seasonal ADR |
| Net Monthly Revenue | Gross Revenue − Variable Cleaning & Channel Costs |

Notes on the example data:

- **Total cash invested** in this template includes the down payment and furnishing/setup costs only. If you also pay closing costs, purchase taxes, legal fees or renovation costs up front, add them to the furnishing/setup column or add a column, so cash-on-cash ROI reflects all the cash you put in.
- **Gross annual revenue** uses 365 nights. If you block dates for your own use or maintenance, lower the occupancy % to match the nights actually available and booked.
- **Operating costs** (platform fees, management, cleaning not charged to guests, utilities, supplies, insurance, routine repairs) are inputs. List them separately in your own notes so nothing is missed.
- **Debt service** is the annual mortgage or loan payments (principal and interest). Use 0 for a cash purchase.
- **Cap rate** here uses purchase price as the property value. Some investors use total project cost or a current market valuation instead; state which you use.
- **Net monthly revenue** in the seasonal planner is before fixed costs such as mortgage payments, insurance, property taxes or fixed management fees.
- Taxes on income are not included. Treatment depends on where the property is and where you live, so check locally.

Definitions vary between markets, platforms and lenders. Write down the definitions you use and apply them consistently when comparing properties.

## How to use these well

- **Use conservative occupancy and rates.** Base assumptions on comparable listings across a full year, not only peak months.
- **Model the low season.** A property that only works in peak months may not cover fixed costs across the year.
- **Check the rules first.** Whether short-term rentals are allowed, and on what terms, depends on local law and on building or community rules.
- **Include setup and replacement costs.** Furnishing, linens and equipment wear out and need replacing.
- **Keep guest data private.** Store guest information securely and only as long as needed, following the privacy rules that apply to you.
- **Keep safety equipment maintained.** Smoke and carbon monoxide alarms, fire extinguishers and safe access are part of operations, not extras.

## Contributing

Contributions from anywhere in the world are welcome: better wording, translations, formula corrections, or new templates. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 Rustic Ridge. Use, adapt and share freely, including commercially. Templates are not financial, investment, tax, legal or property management advice.

---

<sub>

**Want the full Excel/PDF toolkit?** These starters cover the essentials. From [Rustic Ridge](https://rusticridge.gumroad.com?utm_source=github&utm_medium=readme&utm_campaign=str-property-yield-roi-kit): the paid [Short-Term Rental & Property Yield ROI Toolkit](https://rusticridge.gumroad.com/l/real-estate-str-roi-toolkit/LAUNCH25?utm_source=github&utm_medium=readme&utm_campaign=str-property-yield-roi-kit), also available on [Payhip](https://payhip.com/b/nyV5e?utm_source=github&utm_medium=readme&utm_campaign=str-property-yield-roi-kit), [Ko-fi](https://ko-fi.com/s/43557bdd4e?utm_source=github&utm_medium=readme&utm_campaign=str-property-yield-roi-kit) and [Fourthwall](https://rustic-ridge-shop.fourthwall.com/products/real-estate-str-roi-toolkit?utm_source=github&utm_medium=readme&utm_campaign=str-property-yield-roi-kit). Use code `LAUNCH25` for 25% off on Gumroad. Want all 10 toolkits? Get the [$149 All-Access Bundle](https://rusticridge.gumroad.com/l/all-access-bundle?utm_source=github&utm_medium=readme&utm_campaign=str-property-yield-roi-kit).

</sub>
