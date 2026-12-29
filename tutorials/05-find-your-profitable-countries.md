# How to find your profitable countries

**By the end you can work out profit per country for one app and decide where to spend more, where to spend less and where to wait.**

**Time:** 12 min · **Level:** Beginner · **You need:** last month's payout and ad spend per country, and the [country profit sheet](../templates/country-profit.csv)

## Why it matters

An app can make money in total and still lose it in half of its countries. The total hides it: one strong country pays for the weak ones. Prices, ad costs and tax differ from country to country, so the only fair test is profit for each one.

## Step 1: Collect two numbers per country

| Number | Where to find it |
|---|---|
| **Payout**, after refunds | App Store: `Units x Developer Proceeds`, by `Country Code`. Google Play: the earnings report, by buyer country |
| **Ad spend** | Your ad platforms' reports, split by country |

Use the same full month and the same currency for both. Not sure what payout means? Read [tutorial 1](01-the-three-revenue-numbers.md).

**Done when:** every country with spend or payout has one row.

## Step 2: Work out profit and ROAS

```text
Profit = Payout - Ad spend
ROAS   = Payout / Ad spend
```

One app, one month, with invented numbers:

| Country | Payout | Ad spend | Profit | ROAS | Installs from ads |
|---|---:|---:|---:|---:|---:|
| United States | $6,000 | $4,000 | **$2,000** | 1.50x | 1,600 |
| Germany | $1,800 | $900 | **$900** | 2.00x | 450 |
| Brazil | $500 | $1,100 | **-$600** | 0.45x | 2,200 |
| Japan | $240 | $100 | **$140** | 2.40x | 25 |
| Canada | $700 | $0 | **$700** | | 0 |
| **Total** | **$9,240** | **$6,100** | **$3,140** | 1.51x | 4,275 |

The total looks healthy. But Brazil lost $600, and without its ads the app would have kept more.

**Done when:** the profit column adds up to your total profit.

## Step 3: Check for enough data

Japan has the best ROAS, but only 25 installs. One buyer more or less changes it a lot. Set a minimum before you judge a country, for example 100 installs, and mark smaller ones as "wait".

**Done when:** every small country is marked "wait".

## Step 4: Give the ads time to pay back

People often pay weeks after they install, above all with free trials. If you started ads in a country this month, its profit will look worse than it is.

Look at the last two or three months before you cut a country. A loss that shrinks every month is not the same as a loss that stays.

**Done when:** you know how long ago the ads in each losing country began.

## Step 5: Decide

| Situation | Decision |
|---|---|
| Profit, with enough data | **Spend more**, in small steps |
| Loss that shrinks each month | **Keep** and watch |
| Loss that stays for several months | **Spend less**, or change the price or the ads |
| Too little data | **Wait** |
| Payout with no ads | **Test** a small budget |

For the example: spend more in Germany, keep the United States, look at Brazil's last months, wait on Japan and test Canada.

> [!TIP]
> When you raise a budget, check ROAS again after a few weeks. The next dollar usually brings back less than the first one.

## Try it yourself

In France, payout was $1,200, ad spend was $1,500 and ads brought 600 installs. The month before, payout was $700 on the same spend. What are profit and ROAS in both months, and what do you decide?

<details>
<summary><strong>Show the answer</strong></summary>

- Month before: 700 - 1,500 = **-$800**, and 700 / 1,500 = **0.47x**
- This month: 1,200 - 1,500 = **-$300**, and 1,200 / 1,500 = **0.80x**
- There is enough data and the loss is shrinking fast, so **keep** it and look again next month.

</details>

## Common mistakes

- **Adding all of Europe together.** Germany can hide a loss in Italy. Use one row per country.
- **Using customer paid for revenue.** Tax rates differ by country, so high-tax countries look better than they are.
- **Judging by installs.** Brazil has the most installs in the example and the biggest loss.
- **Cutting a country after one bad month.** Look at the trend first.

## Checklist

- [ ] Payout and ad spend cover the same month and currency
- [ ] The rows add up to the app's total profit
- [ ] Countries with few installs are marked "wait"
- [ ] Every other country has one decision, with a date to look again

## Official sources

- Apple: [Summary Sales Report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/summary-sales-report/)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)

---

[← All guides](../README.md)
