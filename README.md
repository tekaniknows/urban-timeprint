# Urban Timeprint

**Third place at Hack4Dev · Shap Shooters (Team 5)**

Urban Timeprint uses Landsat satellite histories to estimate the dominant
building-age group in each pixel. We trained models on labelled observations
from Madrid and adapted them to Amsterdam using a small number of local labels
per age group.

## My contribution

I compared using the first valid Landsat observation each year with taking
the median of all valid observations that year. I kept the 231 engineered
features, modelling approach and Amsterdam evaluation splits fixed.

| Experiment | Average macro F1 | Macro F1 at 25 labels per class |
| --- | ---: | ---: |
| First valid observation | 70.62% | 69.61% |
| Annual median | 71.00% | 70.00% |
| Final team ensemble | 71.29% | 70.42% |

At 25 labels per class, annual-median preprocessing improved three age
groups and reduced F1 for the pre-1945 group by 0.76 percentage points.
These are team experiment results. The third-place finish is the
competition placement.

## Notebook order

Run notebooks 01–06 in Jupyter: annual-median preprocessing, seasonal and
sustained-change features, baseline, final ensemble, six-trial evaluation,
and feature ablation. Notebook 07 is an optional team briefing.

The notebooks require access to the competition inputs. This repository
has not yet been verified end to end from a fresh checkout.

## Team

Built by Shap Shooters, Team 5, for Hack4Dev.
