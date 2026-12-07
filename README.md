# COVID-19 Deaths in Four African Countries (2022)

*Sudan, Egypt, Kenya and South Africa.*

## My Question
How can I compare reported COVID-19 deaths in these countries, and what should readers be careful about?

## Something I Noticed in Sudan
In Sudan, the 7-day average was about **0.03** deaths per million on 3 March. On 4 March, it went up to **2.77**. It stayed almost the same until 10 March. On 11 March, it went back to about **0.03**.

I don't know why yet. **I will check if it is because of late reports or a data update.**

## What I Used
**Daily new confirmed COVID-19 deaths per million people (7-day average)**

- **Per million:** because the countries have different population sizes.
- **7-day average:** to make the line easier to read. It can also hide quick changes.
- **Be careful:** some deaths may not be reported, and countries may record deaths in different ways.

<img width="752" height="452" alt="Daily COVID-19 deaths in four African countries" src="https://github.com/user-attachments/assets/2ed9126a-2741-4c1e-b752-9ed75e77edc6" />

## Comparison by Week
I compared the same countries in 2022 again, but this time by week. I downloaded weekly data from Our World in Data and added it to my Excel file.

**Why by week?**
- It is easier to see which weeks had more reported deaths.
- I took one value every 7 days (every Friday), so no day is counted twice.
- I added the 52 weeks to get a total for each country (1 January to 30 December 2022).

In Sudan, the week ending 4 March had 19.42 reported deaths per million. This is about 58% of Sudan's total (33.55). It is the same jump I noticed in the daily chart. I still don't know why.

<img width="752" height="566" alt="Weekly comparison of COVID-19 deaths" src="https://github.com/user-attachments/assets/b56df1b5-b3d2-4de8-8396-b9b9b5a58855" />

## Key Findings
1. **South Africa had the most reported deaths in 2022:** 184.47 per million. This is about 6.8 times Egypt (27.30) and about 32 times Kenya (5.75).
2. **Sudan (33.55) is a little higher than Egypt (27.30), but I am not sure about this order.** One week in Sudan (ending 4 March) has 19.42 per million. This is about 58% of Sudan's total. Without this week, Sudan is about 14.13, which is lower than Egypt.
3. **The weekly chart shows when each country had its highest weeks.** South Africa was highest in January and February. Sudan has one sharp spike in early March.
4. **Kenya has the lowest numbers, and also the most zeros** (183 of 365 days). This may mean fewer reports. It does not prove that no deaths happened.

*Totals are from 1 January to 30 December 2022, because the last full week ends on Friday 30 December.*

## Recommendation
**Publish the 2022 totals per million together with the weekly chart. Call them "reported deaths", not "actual deaths".**
- Use South Africa as the main message. The gap is big, so one unusual week does not change it.
- Do not say Sudan is higher than Egypt as if it is sure. They are close, and one week changes the order.
- Show the weekly chart, so readers can see unusual weeks. The yearly total alone can hide them.
- Explain that countries report deaths in different ways.

## How I Handled Unusual Values
- I kept all 1,460 records. I did not change or delete any value.
- I kept the 372 zeros. A zero means no reported deaths. It does not prove that no deaths happened.
- I kept Sudan's week ending 4 March. I only calculated the total without it, to see its effect.
- I don't know the reason yet. It may be late reports, a data update, or a real short rise.

## Main Limitation
These are **reported** deaths, not necessarily all deaths. Countries test, record and report in different ways, and the dates are report dates, not death dates. Per million only fixes population size. So these numbers help compare patterns, but they cannot prove which country was hit harder.

## Project Files and Sources
- [Our World in Data: COVID-19 Deaths](https://ourworldindata.org/covid-deaths) (data source)
- [My chart on Our World in Data](https://ourworldindata.org/grapher/covid?time=2022-01-01..2022-12-31&country=EGY%7EKEN%7EZAF%7ESDN&metric=deaths&interval=avg_7d&relative=relative) (daily, 7-day average)
- [Original daily data](Data/covid.csv) (four countries, 1 January to 31 December 2022)
- [Original weekly data](weekly-covid-deaths-per-million-people.csv) (used for the weekly comparison)
- [My Excel file](Analysis%20covid%2019.xlsx) (prepared data, cleaning log, analysis and charts)

*Source: World Health Organization data, from Our World in Data.*
