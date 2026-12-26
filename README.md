# Which Hillstrom email should customers receive?

**Send the Mens email to all customers** under the cost assumptions below. Both emails increased average profit compared with sending no email. The Mens email had the larger estimated gain.

The Hillstrom experiment randomly assigned each customer to one of three groups. The analysis compares customers by assignment, whether or not they opened the email.

## Profit per customer

The analysis assumes a 40% margin on purchases and a cost of 0.01 per email. A customer who spends 10 after an email contributes 3.99 in profit.

| Email vs. no email | Profit gain | 95% confidence interval | Holm-adjusted p |
| --- | ---: | ---: | ---: |
| Mens | +0.298 | 0.185 to 0.415 | ≈0.00020 |
| Womens | +0.160 | 0.058 to 0.263 | ≈0.00110 |

Both emails passed the [decision rules](reports/experiment_spec.md).

- The minimum practical gain was 0.05 per customer.
- The lower 95% confidence limit for visits had to exceed −0.2 percentage points.
- The corresponding limit for conversions had to exceed −0.1 percentage points.

The tests compare each email with the control group. The Holm correction limits the overall risk of a false positive to 5% across these two tests.

[Decision memo](reports/decision_memo.md) · [Main results](reports/tables/main_results.csv) · [Visit and conversion checks](reports/tables/guardrails.csv)

## Did targeting help?

The targeting model used information available before the experiment. It decided who should receive the Mens email.

| Policy | Share emailed | Estimated profit per customer | 95% confidence interval |
| --- | ---: | ---: | ---: |
| Send to everyone | 100% | 0.558715 | 0.469296 to 0.654596 |
| Send only to selected customers | 65.32% | 0.433482 | 0.355487 to 0.513429 |

These are estimates of total profit per customer. The first table shows gains over the control group.

The model used separate outcome estimates for each group. Cross-fitting kept each customer's outcome out of their own prediction. The [doubly robust estimates](reports/extension/policy_value_binary.csv) gave targeting a lower value, so I stopped there.

## Check the analysis

- [Group sizes](reports/tables/srm.csv) and [customer characteristics](reports/tables/balance.csv) show how closely the groups matched before treatment.
- The [analysis plan](reports/analysis_plan.md) describes the one-sided tests and two-sided bootstrap intervals.
- [Spending checks](reports/tables/robustness.csv) cap or remove large purchases. A few large purchases account for part of the gain.
- The [profit table](reports/tables/profit_sensitivity_grid.csv) shows how the results change with margin and email cost.

The dataset does not track long-term effects on unsubscribes, complaints, or customer retention. More customer history could change the targeting results.

## Run the analysis

Use Python 3.11 or later and uv. Set `data.input_csv` in [config/config.yaml](config/config.yaml) to the location of your Hillstrom CSV file.

Run the main analysis from the project folder.

```bash
uv sync
uv run python src/run_analysis.py --config config/config.yaml --output reports
```

Run the targeting analysis separately.

```bash
uv run python src/heterogeneity.py --config config/config.yaml --output reports/extension
```

See the [tables](reports/tables/), [figures](reports/figures/), and [targeting diagnostics](reports/extension/diagnostics_verdict.md).
