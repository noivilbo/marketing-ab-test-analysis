# Did the Ad Actually Work? A Simple A/B Test Analysis

A company showed some people an **ad** and others a neutral **public service announcement (PSA)**. Did the ad lead to more purchases?

I analyzed the data with Python and double-checked the numbers in Excel.

## The Answer

**Yes. The ad worked.**

|                     | People | Bought | Conversion rate |
|---------------------|-------:|-------:|----------------:|
| Saw the **ad**      | 564,577 | 14,423 | **2.55%** |
| Saw the **PSA**     | 23,524  | 420    | **1.79%** |

- People who saw the ad bought **about 43% more often** than people who saw the PSA.
- This is very unlikely to be luck. The sample was big enough to trust the result.

![Conversion rate: ad vs PSA](figures/conversion_by_group.png)

## What I Would Tell the Marketing Team

1. **Keep running the ad.** The improvement is real.
2. **Don't create targeting rules** (like "only show ads on Mondays") from this data. When I split the results by day or hour, the groups became too small to be reliable.
3. **Next step:** measure revenue and ad cost, not just purchases, to see if the ad is worth the money.

## Things to Keep in Mind

- **Unknown data source.** The dataset's author doesn't say if it is real or simulated. This project is a practice exercise in analysis, not proof about a real campaign.
- **Small comparison group.** Only about 4% of people saw the PSA.
- **Only purchases were measured.** There is no data on revenue, cost, or long-term effects.
- **Hard to prove the ad caused it.** This only holds if people were put in each group at random. The data doesn't say how they were chosen.

## How I Checked My Work

I rebuilt the main calculation in Excel using plain formulas, then compared it with my Python results. Every number matched.

You can see it in `excel/ab_test_excel_check.xlsx`.

<details>
<summary><b>Technical details</b> (for readers who want the statistics)</summary>

### Main results

- Difference in conversion rate: **+0.77 percentage points** (95% confidence interval: 0.59 to 0.94)
- Relative lift: **+43%** (95% confidence interval: +30% to +57%)
- Two-proportion z-test: z = 7.37, p < 0.001
- Effect size (Cohen's h): 0.053, which is small in standardized terms but meaningful for a conversion rate

### Was the test big enough? (Power analysis)

- With 80% power, the smallest difference this test could detect is 0.26 percentage points (14% relative), about one third of the difference actually observed.
- About 2,900 control users would have been enough. The test had 23,524.

### Breakdowns (exploratory only)

- **By weekday:** the ad did better every day. After correcting for multiple tests (Holm correction), 5 of 7 days were statistically significant. Thursday and Sunday were not, but each has only about 3,000 control users, so that is not evidence of "no effect".
- **By hour:** the ad did better in 21 of 22 hours tested, but only one hour (14:00) was significant after correction. With 29 tests in total, that is about what chance alone would produce.
- These breakdowns are ideas for a future experiment, not rules to act on.

### Excel vs Python

| Metric                | Excel              | Python             | Match |
|-----------------------|-------------------:|-------------------:|:-----:|
| Difference (ad - psa) | 0.7692%            | 0.7692%            | OK    |
| Std. error (pooled)   | 0.10437%           | 0.10437%           | OK    |
| z                     | 7.3701             | 7.3701             | OK    |
| p-value               | 1.71e-13           | 1.71e-13           | OK    |
| 95% CI (Wald)         | 0.5951% to 0.9434% | 0.5951% to 0.9434% | OK    |
| Relative lift         | 43.09%             | 43.09%             | OK    |

The notebook also reports an Agresti-Caffo interval from `statsmodels` (0.587 to 0.936 pp), which differs slightly from the Wald interval used in Excel.

### Method

1. **Data checks:** valid group labels, yes/no outcome, no missing values, no user in both groups.
2. **Main test:** two-proportion z-test (by hand and with `statsmodels`), confidence intervals, relative lift, Cohen's h.
3. **Power analysis:** minimum detectable effect and required sample size.
4. **Segments:** tests by weekday and hour, skipping groups with fewer than 30 users, with Holm correction applied within each family.
5. **Ad exposure (`total_ads`):** described only, since it is measured after people are assigned and can be affected by the ad itself.

### Extra limitations

- The planned split between groups isn't documented, so I couldn't check whether the split matches the plan.
- Overnight hours have no control conversions, so those estimates are unstable.
- Holm correction was applied separately to weekdays (7 tests) and hours (22 tests), not across all 29, and the segment analysis was not planned in advance.

</details>

## How to Run It Yourself

```
python -m venv .venv
.venv\Scripts\activate          # Windows (cmd)
pip install -r requirements.txt
jupyter notebook
```

1. Download `marketing_AB.csv` from [Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) and place it in `data/raw/`.
2. Open `notebooks/01_ab_test_analysis.ipynb` and run all cells. It saves three CSV files to `data/processed/`.
3. Open `excel/ab_test_excel_check.xlsx` to see the Excel check.

## Dataset

[Marketing A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) on Kaggle (CC0 public domain license). The raw file is not included in this repository.

## Project Structure

```
marketing-ab-test-analysis/
├── data/
│   ├── raw/                  # marketing_AB.csv (not tracked)
│   └── processed/            # CSVs created by the notebook
├── notebooks/
│   └── 01_ab_test_analysis.ipynb
├── excel/
│   └── ab_test_excel_check.xlsx
├── figures/
│   └── conversion_by_group.png
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Tools

Python (pandas, numpy, matplotlib, statsmodels, scipy) and Excel/LibreOffice.