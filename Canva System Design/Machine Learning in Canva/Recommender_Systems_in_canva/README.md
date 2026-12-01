# Recommender Systems in canva

[Original PDF](Recommender_Systems_in_canva.pdf)

![Page 1 preview](image.png)

Unexpected results come in two forms: empty recommendations and irrelevant results.

1. Empty recommendations:

a. Users who have limited interactions. The model might not be confident

enough in the results it provided to give a good personalized recommendation.

b. Application logic when the condition isn't suitable to use a

recommendation model. For example, there's a model trained to recommend the next template based on your last-used template, and if you haven't used any templates

c. Solution: One approach is to have some understanding of what's popular

and engaging for most users. In these cases, the result can be a fallback set of outputs based solely on features we know and can infer from the request. These can include the users' geographical locations, the time of year, language settings, and the devices they are using, to name a few.

2. Irrelevant results: fix them by testing the recommendation model on validation sets and measure success across different metrics across different aspects of the model. There are server layers, data manipulation code, fallback code, etc., that need to work together. For this, it's possible to add tests to check the recommendation server is functioning as a whole.

3. High Latency: Using a combination of vertical and horizontal scaling is beneficial. We have an auto-scaling policy that horizontally scales our fleet based on the average number of requests for each instance.

a. Caching: To solve the latency problem, we introduced near-line inference

into our service. This means actively updating recommendations in the background and storing them in a caching layer while the user interacts with the system. An example of this approach at Canva is our template

recommendation model. Template recommendations occur whenever a user interacts with a template, for example, when creating a new design from the Canva template page or applying a new template from the Canva editor. This gives us time in between these interactions to pre-calculate our predictions and reduce the latency when users request fresh recommendations. Every time a user interacts with a template, in the background, we call the recommendation models and update the caches for that user with the new recommendations.

b. Optimizing the model: A performance profiling step is very useful here,

where we can check the speed of the newly trained models and generate a performance profile of the code. This is useful in the cases where the overall model is not fast enough, we know where to optimize it.

The two main ways to handle the situation are either a rollback or a switch-off. We generally prefer to roll back whenever possible because we still provide the benefit of the model to our users. It's important that each model has an independent controller so that switching off any single model doesn't affect other models. Turning these models off can either set the model into a fallback state where it provides generic fallback recommendations for everyone, or it can just return no results for every request.
