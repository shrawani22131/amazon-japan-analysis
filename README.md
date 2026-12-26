# Amazon's Japan Business, 2021-2025

An independent Power BI project by Shrawani Shinde. Not affiliated with Amazon.

[Open the interactive dashboard](https://app.powerbi.com/view?r=eyJrIjoiOTljMDc2OGYtY2E5MS00ODU1LWJhOWUtZDQwMWM4YTVlMGJjIiwidCI6IjYyNzU1ZWQzLTJjNmEtNGVmNi1iMjc3LWM4MTYyZDY2NzRiYSJ9)

![Dashboard](dashboard.png)

## Questions
1. How have Amazon's net sales in Japan changed over five years?
2. How does Japan's growth compare with Germany, the UK and the US?
3. What share of Amazon's total sales comes from Japan?

## Data
Net sales by country from Amazon's 2022 and 2025 Annual Reports, in US$ millions. 2020 is included only to calculate 2021 growth.

## Method
- Typed the figures into a CSV file and loaded it into Power BI.
- Wrote DAX measures for total sales, yearly growth, share of total and yen-based growth.
- Estimated yen values with approximate annual average rates (the `Rate` column, yen per US$).

## Findings
- Japan's net sales rose from US$23.1B in 2021 to US$30.7B in 2025 (+33%).
- Over the same period Japan grew faster than Germany (23%), but more slowly than the UK (35%) and the US (56%).
- Japan's share of total sales was 4.9% in 2021 and 4.3% in 2025.
- Dollar growth rose to 12.0% in 2025, while estimated yen growth slowed to 10.7% (26.6% in 2022).

## Recommendation
Track Japan's performance in both yen and dollars.

## Limitations
- Yen figures are estimates, not numbers reported by Amazon.
- The data does not explain why sales changed.
- Only Japan, Germany, the UK, the US and the company total are included.

## Next steps
Study product category and customer data to understand the slowdown in yen growth.

## Files
- `amazon_sales.csv`: the data
- `dashboard.png`: dashboard image
- `Shrawani Shinde Amazon Japan Analysis.pdf`: two-page summary
- `.pbix` file: the Power BI report
