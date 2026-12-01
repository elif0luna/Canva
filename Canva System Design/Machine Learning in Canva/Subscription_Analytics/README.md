# Subscription Analytics

[Original PDF](Subscription_Analytics.pdf)

we needed a stack that meets the following criteria:

Scalability: Subscription data needs to be transformed in such a way that model tables and reports built on top of it can easily scale as Canva introduces additional plans, pricing, and payment gateways.

Flexibility: Data has to be granular enough to be segmented in a variety of dimensions, and to define key metrics that meet our ever evolving business needs.

Trustworthy: Data quality is crucial, especially for the subscription service, because insights and reports generated from the data enable the Product and Growth teams' decision making. Our revenue and churn data are also critical for management and for investors to monitor the overall health of the business.

Accessibility: Data is not useful unless it is accessible to Canva's internal teams including Product, Growth, Finance, Design, and Engineering.

![Figure from page 2](image.png)

High-level view of subscription data pipeline

We had to migrate our subscriptions tables and associated tables, such as payment charges, to Snowflake, basically translating tables written in Presto and

Hive to the Snowflake SQL dialect. The data build tool (dbt), in particular, was a very useful tool that allowed us to template and share common user defined functions. We can now measure churn on a more granular level. The introduction of data visualisation tools, including Mode and Looker, allowed Product and Growth teams to also self-serve if they have data questions.

Forecasting Churn: We define it as a subscriber no longer wanting to subscribe to Canva Pro by cancelling their recurring payments.

Voluntary churn refers to a subscription being cancelled because of the subscriber actively cancelling their subscription. Involuntary or delinquent churn refers to a subscription being cancelled not because of the direct action of the subscriber in cancelling the subscription. This latter category of churn could be because of missed subscription payments causing an automated cancellation. Here, we focus on voluntary churn on a per-subscriber basis. This is then linked to subscriber LTV to be used in various applications in finance and marketing.

Modelling Churn: If we look at a single subscriber, for each month, the subscriber either retains or churns.

We instead use the Fader-Hardie model, which at its core, assumes every subscriber has a different churn probability, which can be described by a probability distribution, which is a Beta distribution. As Canva subscribers come from all over the world and design on a variety of devices, for reporting purposes, we had to forecast churn on a per country and per platform basis. We also adapted the model to monthly and yearly subscriptions, which have very different churn rates. Churn typically happens on a yearly basis for yearly subscriptions.

Role of ML: Machine learning is being applied to help map out the conversion funnel at Canva. We have a trial-to-paid predictor which provides insights and ideas on intervention of trialling users who are unsure about converting to a subscription. At present, our models are based on logistic regression, but we are experimenting with tree-based models, such as XGBoost.
