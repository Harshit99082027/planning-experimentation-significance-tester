# Planning Experimentation Significance Tester

Statistical testing for planning experiments on simulated store-week data: Welch t-tests, confidence intervals, effect sizes and minimum detectable effect for conversion and units.

**Data:** labelled simulated data generated in `analysis.py` (seed 42); no real company or client data.

## Method
Generated 4,000 labelled simulated store-weeks split Test/Control. Compared conversion and units with Welch t-tests, 95% confidence intervals, Cohen's d and an 80%-power minimum detectable effect, separating significant lift from noise.

## Findings
- Conversion lift 6.2% (diff 0.0069, 95% CI 0.0052 to 0.0086, p=3.1e-15): statistically significant, not just a higher average.
- Units lift 3.8% with Cohen's d 0.22; effect is real but modest, so rollout economics still need margin and markdown guardrails.
- Minimum detectable conversion effect at 80% power is about 0.0025 (2.2% relative), the bar future tests should be sized against.

## Limitations
Simulated, independently drawn store-weeks; real tests need randomisation checks, novelty effects, clustering by store and pre-registered guardrail metrics.

## How to run
```bash
pip install pandas numpy scipy
python3 analysis.py
```
Outputs are written to `outputs/` and source extracts to `data/`.

## Action and impact
Finding: 6.23% conversion lift, p below 0.001, units up 3.81%. Action: rollout decision with 2.2% minimum detectable effect as guardrail for future tests. Impact: 45.4 extra units per store-week; scaling to 2,000 control store-weeks implies about 90,830 incremental units. Simulated data, projected.
