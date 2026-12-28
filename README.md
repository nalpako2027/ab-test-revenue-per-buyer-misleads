# ✨  How Revenue per Buyer Misleads: A Common A/B Testing Metric That Distorts Marketing Decisions

> 🚧 **Under construction.** This page describes the study plan. The notebook and results files will be added as the project steps are finalized (a draft analysis already exists).

## 🎯 Business Problem

A retailer tested two email campaigns, one featuring men's merchandise and one featuring women's merchandise, against sending no email. Management needs to know whether the emails increase revenue and which campaign performs better.

A marketing analyst compares **revenue per buyer** across the groups, finds no significant difference, and recommends ending the campaigns. This metric has a hidden problem. The email can change *who becomes a buyer*, so comparing only buyers can bias the result even in a randomized experiment (Montgomery et al., 2018). However, it should be noted that not all filtering is harmful. Keeping only users who were exposed to the change can reduce noise (Kohavi et al., 2009), as long as the treatment does not affect who is kept. Keeping only buyers does not meet this condition.

**Research question:** Is revenue per buyer a valid measure of the emails' causal effect on revenue?

*The analyst and the recommendation are an illustrative scenario. The data come from a real experiment.*

## 📂 Data

The study uses the MineThatData e-mail dataset (Hillstrom, 2008). It contains 64,000 customers who had purchased within the previous year. They were randomly assigned to a men's email, a women's email, or no email, with about one third in each group. The primary outcome is dollars spent in the two weeks after the campaign.

The data are not stored in this repository. They can be downloaded from the [original source](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html).

## 🔧 Planned Method

1. **Check the experiment.** Test for sample ratio mismatch, which signals data quality problems (Fabijan et al., 2020), and for baseline balance. Conduct a power analysis to find the minimum detectable effect at 80% power.
2. **Reproduce the misleading metric.** Compare revenue per buyer among buyers only.
3. **Diagnose the problem.** Test whether the emails change the conversion rate and whether buyers differ at baseline. A nonsignificant balance test would not rule out bias (Montgomery et al., 2018).
4. **Conduct the correct analysis.** Estimate the intention-to-treat effect on revenue per customer. Keeping every customer in the assigned group preserves the balance created by randomization (Gupta, 2011). Spend is highly skewed, so the mean needs a large sample to be approximately normal (Kohavi et al., 2014). A bootstrap will therefore be used as a robustness check. The three pairwise comparisons, including men's versus women's email, will be adjusted with the Holm (1979) procedure at a 0.05 significance level.
5. **Bound the effect on spend per buyer.** Estimate Lee (2009) bounds for customers who would buy with or without the email. This assumes that the email never stops anyone from buying.
6. **Evaluate CUPED.** Use past-year spend to reduce variance. The gain depends on how strongly the covariate correlates with the outcome (Deng et al., 2013), so its shortcomings will also be examined.
7. **Translate the results into a business decision.**


## 🛡️ Validity Threats

This study considers the four types of validity in Shadish et al. (2002).

- **Internal validity:** Random assignment addresses selection bias, but it does not protect against differential attrition (Shadish et al., 2002, p. 59). Keeping only buyers creates a similar problem, because the email can change who remains in the analysis. The main analysis will therefore include all randomized customers.
- **Statistical conclusion validity:** Low power, violated test assumptions, and repeated testing will be addressed with a minimum detectable effect, a bootstrap check, and the Holm correction.
- **Construct validity:** Revenue per buyer does not represent the effect on total revenue, so revenue per customer will be the primary outcome.
- **External validity:** The data cover recent customers of one retailer over two weeks in 2008, so the size of the effect may not generalize to other settings. The warning about the metric applies more broadly, to any experiment in which the treatment can change who buys.


## ⚠️ Scope

- The dataset is public, and a draft analysis already exists.
- The outcome is revenue, not profit. The data contain no costs or margins.
- The data contain no unsubscribe information. The analysis also assumes that one customer's email does not affect another customer's spending.

## 📚 References

Deng, A., Xu, Y., Kohavi, R., & Walker, T. (2013). Improving the sensitivity of online controlled experiments by utilizing pre-experiment data. In *Proceedings of the Sixth ACM International Conference on Web Search and Data Mining* (pp. 123-132). https://doi.org/10.1145/2433396.2433413

Fabijan, A., Bajpai, V. K., Blanarik, T., Caughron, M., Chen, K., Zhang, R., Gustafson, A., Budumuri, V. K., & Hunt, S. (2020, September 14). *Diagnosing sample ratio mismatch in A/B testing*. Microsoft Research. https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/

Gupta, S. K. (2011). Intention-to-treat concept: A review. *Perspectives in Clinical Research, 2*(3), 109-112. https://doi.org/10.4103/2229-3485.83221

Hillstrom, K. (2008, March 20). *The MineThatData e-mail analytics and data mining challenge*. MineThatData. https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html  

Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics, 6*(2), 65-70.



Kohavi, R., Deng, A., Longbotham, R., & Xu, Y. (2014). Seven rules of thumb for web site experimenters. In *Proceedings of the 20th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (pp. 1857-1866). https://doi.org/10.1145/2623330.2623341  

Kohavi, R., Longbotham, R., Sommerfield, D., & Henne, R. M. (2009). Controlled experiments on the web: Survey and practical guide. *Data Mining and Knowledge Discovery, 18*(1), 140-181. https://doi.org/10.1007/s10618-008-0114-1


Lee, D. S. (2009). Training, wages, and sample selection: Estimating sharp bounds on treatment effects. *The Review of Economic Studies, 76*(3), 1071-1102. https://doi.org/10.1111/j.1467-937X.2009.00536.x

Montgomery, J. M., Nyhan, B., & Torres, M. (2018). How conditioning on posttreatment variables can ruin your experiment and what to do about it. *American Journal of Political Science, 62*(3), 760-775. https://doi.org/10.1111/ajps.12357  

Shadish, W. R., Cook, T. D., & Campbell, D. T. (2002). *Experimental and quasi-experimental designs for generalized causal inference*. Houghton Mifflin.****
