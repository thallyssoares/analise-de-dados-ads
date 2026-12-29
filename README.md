# Google Ads Elasticity & Marginal ROAS

An exploratory marketing analytics project on how attributed revenue varies with advertising spend, using transformed Google Ads and GA4 exports. This notebook demonstrates data preparation, response-curve modeling, average and marginal return on ad spend (ROAS), and the limitations of observational evidence.

## Questions

- How does the estimated revenue response change with spending within the observed range?
- How do average ROAS (revenue / spend) and marginal ROAS (derivative of estimated revenue) differ?
- How do paid and organic/direct sessions co-vary?
- How do Performance Max and Shopping campaigns compare descriptively?

## Method

1. Normalize and aggregate Ads and GA4 records by day and campaign.
2. Validate one-to-one join cardinality after aggregation and flag unmatched rows.
3. Fit a quadratic revenue response curve for non-brand campaigns.
4. Solve for average ROAS targets and calculate marginal ROAS from the derivative. Only display crossings or a revenue maximum within observed spend.
5. Compare paid and organic/direct traffic using Pearson correlation and visualize descriptive campaign differences.

## Interpretation

The current notebook ran successfully on the included transformed inputs during the December 2026 documentation revision. No unmatched ad day/campaign rows were found in the input join. The observed paid-versus-organic/direct session correlation was approximately -0.02; the fitted non-brand revenue curve had no average ROAS 5.5 crossing within its observed spend range.

These results are illustrative, not a recommendation for a live ad account. Revenue is not contribution profit. Correlation cannot establish or rule out cannibalization, and the input does not measure auction-level inventory or randomized effects of a target ROAS change. Incrementality requires a suitable controlled or quasi-experimental design and cost/margin assumptions.

## Data handling

The dataset is derived from transformed exports, as described by the earlier project documentation, with generic campaign labels and modified numeric values. The current GA4 file further collapses source/medium into three categories (Google paid, organic/direct, other) and non-matching campaign labels into one bucket; rows are aggregated by date, channel, and campaign. The overall session and revenue sums of the previously committed transformed GA4 file are preserved. Notebook outputs were cleared and old specific campaign selectors removed. This reduces exposure in the current revision but does not certify that transformed data cannot identify a customer or that use/publication is authorized. Original dates and transformed aggregates remain. Prior commits remain intact; a separate historical privacy review and dataset authorization check are necessary before treating this as fully anonymized.

## Run locally

```bash
git clone https://github.com/thallyssoares/analise-de-dados-ads.git
cd analise-de-dados-ads
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook src/main.ipynb
```

All code cells can run offline from the bundled data (no ad-platform credentials required). The notebook file intentionally contains no stored cell outputs.

## Author

Thallys Soares — AI Engineer / Data Engineer with a background in marketing analytics and experimentation.

[LinkedIn](https://www.linkedin.com/in/thallys-soares-data-engineer/) · [Related article on Medium](https://medium.com/@antoniothallys2017/why-scaling-ads-was-killing-our-profit-d5f31a5e10cc) (historical discussion; the current notebook's interpretation is scoped as above).
