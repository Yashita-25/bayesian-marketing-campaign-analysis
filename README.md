# Bayesian Inference Analysis for Marketing Campaign Effectiveness

This project explores the effectiveness of a marketing campaign using Bayesian inference.
Instead of relying on a single point estimate, the analysis focuses on understanding
uncertainty in conversion performance before and after the campaign.

## What This Project Does
- Treats the problem as a pre- and post-campaign comparison
- Models conversion behavior using a Bayesian Beta–Bernoulli framework
- Estimates campaign lift and credible intervals
- Uses posterior probabilities to support decision-making

## Why Bayesian?
Marketing results are often noisy and ambiguous. A Bayesian approach allows us to
quantify uncertainty directly and answer questions such as:
“How likely is it that this campaign actually helped?”

## Tools Used
- Python
- PyMC (Bayesian modeling)
- pandas
- matplotlib

## Dataset
The dataset contains daily marketing performance metrics, including clicks and
conversions. It is used here for analytical and educational purposes.

## Key Takeaway
The analysis suggests that the campaign is more likely to have reduced conversions
than improved them, although uncertainty remains. This highlights the importance
of cautious, data-driven decisions rather than scaling campaigns prematurely.

## How to Run
1. Open the Jupyter Notebook
2. Run cells from top to bottom
3. All outputs and visualizations are generated within the notebook
