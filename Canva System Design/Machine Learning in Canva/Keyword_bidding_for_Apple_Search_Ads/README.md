# Keyword bidding for Apple Search Ads

[Original PDF](Keyword_bidding_for_Apple_Search_Ads.pdf)

Canva’s initial system for managing these keywords was an SQL-based rules-based system using historical data to determine the keyword quality.

This system relied on a simple multiplicative bid logic, where we calculate the bid multiplier as a function of keyword quality, which we multiply against the previous bid on a per-keyword basis. If the multiplier is a value greater than 1, we increase the bid. If the value was less than 1, we decrease the bid. The system was significantly better than manually inputting a fixed value for each keyword, which the marketing team did. We rarely changed our bids, contributing to lower return on ad spend because every keyword (including many under-performing ones) were being bid on and won.

Apple Search Ads only reports back information about the number of won auctions, so when we get outbid, we don’t know by how much or how many impressions we could have won with a higher bid. The information disparity between winning and losing auctions means it's easier for the system to reduce bids than increase them. An ideal system would both:

Explore: Bid at higher amounts irregularly to determine if there’s opportunity in outbidding competitors.

Exploit: Bid at amounts most likely to result in the best return for the campaign as a whole.

Our requirements are as follows:

We need to estimate, for each keyword, the return (this can be return on ad spend, internal company metrics, or a blend of these metrics via linear scalarization).

The system has to converge around the reference budget, given by the weekly budget allocation for each campaign.

Allow for the system to explore and exploit opportunities if they present themselves.

![Page 2 preview](image.png)

Provide a level of explainability to stakeholders, who can see what’s happening in the background from time to time.

Our new system is a contextual multi-armed bandit (CMAB) system. We can use CMABs to engage with this Exploration-Exploitation problem. We chose to use that for this problem, inspired by an excellent writeup by the marketing automation team at Lyft. While there are similarities between their system and ours, fundamentally, we’re solving a very different problem. The Lyft system is more general and optimizes a two-side marketplace to acquire riders and drivers. The CMAB looks to find the best combination of ways to move the levers of keyword bids in a campaign to maximize the return and maintain a spend near the budget amount.

This means we need three parts to build an improved system:

Accurately predict the bid amount (per keyword in each campaign) that will get us close to a certain spend.

Accurately predict the return each keyword will make at different spend amounts.

An optimization algorithm that can find the best spends to achieve the objective, given that each campaign has a daily average budget spend target.

You may see this as a closed-loop control system where we need to meet the average budget spend target per week while maximizing returns. We can infer the range of the competitor’s bid based on the number of impressions we win each day:

If we receive significantly fewer impressions than usual, it implies the highest competitor bids are greater than ours.

If we receive significantly more impressions than usual, it implies we have the highest bids as a proportion of our number of bids. We can also estimate our spend based on the number of taps we observed for a keyword from historical records.

When we know the range of values but not the true number, we can use survival analysis to estimate the probability that the bid will be the highest. We have interval-censored data because our bidding scenario has both left and right-censoring.

Speed-to-Return model: the spend-to-return model needs to accurately predict the return on investment at different spend levels on different keywords. It needs to be flexible enough to handle significant changes in business requirements, so must be able to extrapolate to much higher or lower spends that are seen in the dataset. Additionally, because of the way we plan to solve for the most efficient spend values, we also want the function to be differentiable. We use a Hill function as our function curve for each keyword because it fits these criteria and also allows some additional hyperparameters to independently improve the fit for each campaign. We enforce (with two parameters, alpha and gamma) the diminishing returns on each of the keywords historical spend and returns to get a good approximation. We introduce some variety with a technique called Thompson sampling. Instead of fitting a single curve to the data points, we fit a distribution of curves and sample a curve from this distribution each day.

The main challenge with fitting spend-to-return distributions for each keyword is that some keywords have very low variety in spend levels or a low number of datapoints. The solution in this case, inspired by Lyft, is using a separate non-parametric model (LightGBM) that’s trained on every keyword in the dataset and then used as a prior for each keyword curve. We use this model’s predictions at a range of typical spend levels as "synthetic" data points that we can add to the actual data points for a keyword.

Since the campaign spend curves are designated to be differentiable, strictly increasing and have diminishing returns, the problem has exactly one unique global solution. We can solve it with an off-the-shelf numerical solver (in our case, we use L-BFGS) even when the number of keywords in a campaign is in the tens of thousands.

We used a few tricks to improve the speed of the solver including:

Moving from a hard constraint on the deviation from the campaign budget to one that allowed small deviations if it made the solution quicker (soft constraints).

Pre-calculating first order derivatives so the solver doesn’t need to estimate this.

Setting reasonable initial values for spends and setting some bounds on the maximum and minimum spends.
