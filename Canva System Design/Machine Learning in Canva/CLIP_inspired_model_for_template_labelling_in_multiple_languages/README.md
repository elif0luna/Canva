# CLIP inspired model for template labelling in multiple languages

The goal is to *minimize the* ***contrastive loss*** *between the embeddings of these two model outputs*, which in practice makes the keywords that are relevant to the title and text content similar, while ensuring that keywords that are not relevant are dissimilar.

We treat the similarity matrix as **logits**, and use a contrastive loss function to train our model. The main distinction with CLIP loss is that the positive labels are only on the diagonal. **This does not hold true in our training method.**

[Original PDF](CLIP_inspired_model_for_template_labelling_in_multiple_languages.pdf)

![Model architecture](image.png)

Model architecture, which consists of two language models.

**Data Cleaning, Batching and Mixing Batches: To ensure that there were minimal spelling errors in keywords, we chose keywords that appeared at least 30 times across different creators. During training we limit ourselves to the top 1000 keywords per language. This is so that each keyword is seen 'enough' times during the training process.** 

Each batch **contained one language only**. This was done so that at each batch, the keywords come from a single language. This ensures that we do not accidentally give the translated keyword a negative label.

We instead use the **Asymmetric Loss** which is heavily inspired by focal loss in order to side-step mining for these hard examples. The bulk of the loss can be explained by the following equation. The parameter gamma is known as a *focusing parameter*, which penalizes hard-to-classify examples relative to easier-to-classify examples. The asymmetric loss is essentially focal loss but with a stronger `gamma` in the negative case. They do also clip and shift the negative probabilities in order to weaken the effect of negative examples even more. All of this is so that the model can automatically focus on the positive examples.

![Asymmetric loss](image-2.png)

During inference, we take the 1000 most popular keywords per language and serve the 10 highest probability keywords. We further threshold these keywords to ensure only the highest quality keywords are suggested.

 Given that we are using the asymmetric loss we cannot simply use 0.5, and instead choose a lower value instead. We use is to precompute the keyword embeddings for all languages for all 1000 keywords. Since the only thing that is dynamic are the template text inputs, we can keep the keyword side constant.