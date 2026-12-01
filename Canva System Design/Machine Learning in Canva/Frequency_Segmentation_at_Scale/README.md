# Frequency Segmentation at Scale

[Original PDF](Frequency_Segmentation_at_Scale.pdf)

![Page 1 preview](image.png)

To quantify the opportunity for nudging users towards a more frequent need, and to track whether we were successfully doing this over time, we needed to assign frequency buckets to each user. That is, which users typically use Canva weekly, monthly, or longer?

Buy Till You Die (BTYD) models are used in non-subscription settings (for example, someone purchasing from an e-commerce shop) to predict the number of purchases a customer will make in the future given their past transactions.

The BTYD model we tested was the Beta-Geometric/Negative-Binomial (BG-NBD) model, which can be quickly fitted across millions of records using a few user-level features (other versions of BTYD models, like the Pareto/NBD model, require compute-intensive Bayesian model fitting). The inputs required were:

Total days active: The number of days the user was previously active over their entire lifetime since signup.

Days since first active: The number of days since the user was first active in the product.

Last active time: The timestamp when the user was last active in the product.

The model can then output each user's Expected days active in the next N days.

Evaluating BG-NBD on Canva's use case: To assess model fit, we first computed user activity data up to a snapshot date, measured users' actual activity in a holdout period after that date, and finally measured the absolute error in the predicted versus actual active days.

1. Evaluation period: We needed to choose an appropriate period for out-of-sample evaluation of the model. Because many users use Canva on longer time scales, the ground truth of their future activity might be incorrect if we choose a shorter period (seasonality also influences this).

2. Mix of user tenures: Depending on the snapshot date chosen, we'd get a different mix of user tenures; in particular, due to retention effects, more tenured users make up a larger share of the user base as time goes on. As a result, the evaluation results might skew toward how well the model predicts the behavior of tenured users.

We chose a 400-day holdout period to account for a full year of activity, plus any holidays that occur at different times. We performed stratified sampling based on user tenure — this ensured evaluation results were stable and generalizable across the user base.

Sliding window frequency: To capture frequency changes as they occur, we estimate future frequency as the average of the last five inter-activity lengths. Our choice of the window size comes from inspecting the stability of frequency scores over time at the user level, and the desire to recognize movements to weekly frequency (a key aim of the Canva Worksuite) within an experiment period.

Recency Ratio: We decided on a simple but intuitive recency ratio: days since last active divided by estimated frequency. A ratio of one or below means the user currently behaves in line with their historical frequency, so we have reason to believe they'll return to Canva in the future.

We decided to create segments based on combinations of frequency, recency, and tenure values:

Frequency: We bucketed the sliding-window frequency value into weekly, monthly, quarterly, and longer than quarterly.

Recency: Based on a cut-off for the churn probability (and hence recency ratio), we divided users into alive versus potential churn.

Tenure: We separated users within their first month because frequency patterns take time to emerge.

We implemented this segmentation pipeline in our Snowflake warehouse using SQL and dbt. We could implement our frequency and recency features entirely in SQL, allowing us to easily scale the pipeline to hundreds of millions of Canva accounts, measuring not only users' current snapshots but also movements

between segments throughout their lifetime. Our use cases broadly fall under four pillars: tracking dashboards, exploratory analyses, experimentation, and product and marketing targeting.

Tracking dashboards: As a first step, we built new dashboards to track the frequency composition of our user base over time.

Exploratory analyses: Next, we performed simple descriptive analyses to understand the frequency distributions of different user segments, which helped confirm some high-level, intuitive hypotheses. In addition, we partnered with both Machine Learning Engineers and Design Researchers to derive additional quantitative and qualitative signals about frequency transitions.

Experimentation: We have an ongoing program of work to validate these new product hypotheses with A/B experimentation. We developed new experiment metrics that measure transitions to more frequent buckets, so we can identify changes that successfully move the needle on frequency movements.
