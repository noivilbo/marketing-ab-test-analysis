# Marketing A/B Test: Did the Ad Beat the PSA?

A company showed some people an **ad** and others a neutral **public service announcement (PSA)**. Did the ad lead to more purchases?

I analyzed the data with Python and double-checked the numbers in Excel.

**Methods:** hypothesis test, confidence intervals, power analysis, multiple-test correction, Excel cross-check.

## The Answer

**Yes. People who saw the ad bought more often than people who saw the PSA.**

|                     | People | Bought | Conversion rate |
|---------------------|-------:|-------:|----------------:|
| Saw the **ad**      | 564,577 | 14,423 | **2.55%** |
| Saw the **PSA**     | 23,524  | 420    | **1.79%** |

- The ad group's conversion rate was **0.77 percentage points higher**. In everyday terms: **for every 130 people who saw the ad, about 1 extra person bought.**
- That is a **43% relative increase**. The relative number sounds big because the starting rate is small, so keep the 0.77 points in mind too.
- This is very unlikely to be luck. The sample was big enough to trust the result.
- If people were put in each group at random, this supports keeping the ad while its cost is measured (see the notes below).

![Conversion rate: ad vs PSA](figures/conversion_by_group.png)

## Who Drove the Difference?

Almost all of the gain comes from people who saw many ads. Among those who saw the most ads (more than 33), **9.8%** of ad users bought versus **6.0%** of PSA users. For people who saw few ads, the two groups look about the same.

![Conversion by exposure level](figures/conversion_by_exposure.png)

Be careful: the number of ads a person saw is counted *after* they joined the test, so the ad itself can change it. This shows where the difference appears, not that showing more ads causes more purchases.

## What I Would Tell the Marketing Team

1. **Keep running the ad for now, and measure its cost.** The ad clearly lifts purchases, but this data cannot say whether it is worth the money.
2. **Decide with a simple rule.** The ad pays off if each extra purchase is worth more than the cost of showing the ad to about 130 people.
3. **Don't create targeting rules** (like "only show ads on Mondays") from this data. When I split the results by day or hour, the groups became too small to be reliable.
4. **Next step:** collect revenue and ad cost, not just purchases.
5. **Then test how often to show the ad.** Almost all of the gain appeared among people who saw many ads, but this experiment did not decide how many ads each person saw. A new test that randomly assigns the number of ads would show whether showing more ads really leads to more purchases.

## Things to Keep in Mind

- **Unknown data source.** The dataset's author doesn't say if it is real or simulated. This project is a practice exercise in analysis, not proof about a real campaign.
- **Small comparison group.** Only about 4% of people saw the PSA.
- **Only purchases were measured.** There is no data on revenue, cost, or long-term effects.
- **Hard to prove the ad caused it.** This only holds if people were put in each group at random. The data doesn't say how they were chosen.

## How I Checked My Work

I rebuilt the main test and the results by day in Excel using plain formulas, then compared them with my Python results. Every number matched.

The Excel file starts from the summary table exported by the notebook, so it checks the calculations, not the data cleaning. You can see it in `excel/ab_test_excel_check.xlsx`.

<details>
<summary><b>Technical details</b> (for readers who want the statistics)</summary>

### Main results

- Difference in conversion rate: **+0.77 percentage points** (95% confidence interval: 0.59 to 0.94)
- Relative lift: **+43%** (95% confidence interval: +30% to +57%)
- Two-proportion z-test: z = 7.37, p < 0.001
- Effect size (Cohen's h): 0.053, which is small in standardized terms but meaningful for a conversion rate

### Was the test big enough? (Power analysis)

- With 80% power, the smallest difference this test could detect is 0.26 percentage points (14% relative), about one third of the difference actually observed.

### Breakdowns (exploratory only)

- **By weekday:** the ad did better every day. After correcting for multiple tests (Holm correction), 5 of 7 days were statistically significant. Thursday and Sunday were not, but each has only about 3,000 control users, so that is not evidence of "no effect".
- **By hour:** the ad did better in 21 of 22 hours tested, but only one hour (14:00) was significant after correction. With 29 tests in total, that is about what chance alone would produce.
- These breakdowns are ideas for a future experiment, not rules to act on.

![Difference by day](figures/difference_by_day.png)

### Excel vs Python

| Metric                | Excel              | Python             | Match |
|-----------------------|-------------------:|-------------------:|:-----:|
| Difference (ad - psa) | 0.7692%            | 0.7692%            | OK    |
| Std. error (pooled)   | 0.10437%           | 0.10437%           | OK    |
| z                     | 7.3701             | 7.3701             | OK    |
| p-value               | 1.71e-13           | 1.71e-13           | OK    |
| 95% CI (Wald)         | 0.5951% to 0.9434% | 0.5951% to 0.9434% | OK    |
| Relative lift         | 43.09%             | 43.09%             | OK    |

The pooled standard error is used for the z-test. The confidence interval uses the unpooled standard error (about 0.089 percentage points), which is why the two do not line up one-to-one.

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

Tested with Python 3.14.

1. Create and activate a virtual environment, then install the requirements:

   **Windows (cmd)**
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   **macOS / Linux**
   ```
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Download `marketing_AB.csv` from [Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) and place it in `data/raw/`.
3. Start Jupyter (`jupyter notebook`), open `notebooks/01_ab_test_analysis.ipynb` and run all cells. It saves three CSV files to `data/processed/`.
4. Open `excel/ab_test_excel_check.xlsx` to see the Excel check.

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
│   ├── conversion_by_group.png
│   ├── conversion_by_exposure.png
│   └── difference_by_day.png
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Tools

Python (pandas, numpy, matplotlib, statsmodels, scipy) and Excel/LibreOffice.

## License

The code in this repository is released under the MIT License (see `LICENSE`). The dataset is a separate work under CC0.