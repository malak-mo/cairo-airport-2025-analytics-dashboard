# Cairo International Airport: 2025 Analytics Dashboard

An interactive Excel dashboard covering a full year of airport operations, financials and passenger
surveys. Four linked pages, one visual identity, built entirely in Excel.

![Cover](01-cover.jpg)

## The pages

### 1. Flight Operations

![Flight Operations](02-flight-operations.jpg)

1,500 flights in 2025. **72.87% on time**, 367 delayed, 40 cancelled. August is the peak month at 178
flights, February the quietest at 108. EgyptAir alone operates 501 flights, more than the next four
carriers combined.

### 2. Financial Performance

![Financial Performance](03-financial-performance.jpg)

Revenue **$14.95M**, operating costs **$6.61M**, net profit **$8.35M**, a **55.81%** margin. Revenue is
80.86% non-aeronautical. Duty-Free Retail is the single largest profit category at $2.07M, ahead of
Landing and Gate Fees at $1.88M.

### 3. Passenger Experience

![Passenger Experience](04-passenger-experience.jpg)

Average satisfaction 3.47 out of 5, **NPS -42**, average wait 17.08 minutes, average staff score 3.9.
Of 800 surveys, 396 are detractors, 344 passive and only 60 promoters.

## What the data actually says

Three findings that fall out of the numbers rather than the layout:

1. **Terminal 1 is the whole problem.** Average satisfaction is 2.56 at Terminal 1 against 4.00 at
   Terminal 2 and 3.46 at Terminal 3. No other single factor in the dataset separates passengers that
   sharply.
2. **Check-in and security drive the score, passport control does not.** Promoters wait 13.3 minutes at
   check-in and 12.0 at security; detractors wait 21.9 and 19.8. Passport wait is flat across all three
   groups at 15.1, 14.4 and 15.5 minutes, so it is not what is moving the NPS.
3. **The improvement case writes itself.** 740 of 800 passengers are passive or detractors. Fixing
   check-in and security throughput at Terminal 1 moves the largest group of passengers and the largest
   single gap at the same time.

## How it was built

- Excel PivotTables and PivotCharts over three flat tables: 1,500 flight records, 217 monthly financial
  records, 800 survey responses
- Slicers for quarter, month and terminal, wired to the pivots
- `GETPIVOTDATA` for the KPI cards so every headline number is live against the pivot, not typed
- Custom theme, shared header and navigation across the four pages, so it reads as an application
  rather than a set of slides

## Files

| File | What it is |
| --- | --- |
| `Cairo_Airport_Analytics_2025.xlsx` | The workbook, with data, pivots and all four dashboard pages |
| `01-cover.jpg` to `04-passenger-experience.jpg` | Page images used above |

## Note on the data

The 2025 dataset is synthetic, built for portfolio purposes. The figures illustrate the analysis and are
not published Cairo Airport statistics.
