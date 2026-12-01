# Improve internal search design

[Original PDF](Improve_internal_search_design.pdf)

Generating realistic private search datasets: For each query, our labeled dataset therefore consists of a relevant label for the single design the user is trying to re-find with the query and nonrelevant labels for all other designs in the corpus. Each test case then had the following components:

A test query.

A relevant design representing the design the user is searching for with their query.

Optionally, additional designs that could potentially be retrieved by the search query. This was only required for test cases measuring precision, not recall.

Test cases to measure recall: To generate each test case in our dataset, we seeded GPT-4o with a realistic topic for a design. We also specified a design type, such as document, presentation, or Instagram post, which was sampled from the distribution of real Canva design types, and prompted GPT-4o to brainstorm some titles for this design.

Test cases to measure precision: To create test cases to evaluate precision, we require both relevant and nonrelevant designs in the search index for each test query. These designs are unrelated to the query and allow us to create test cases with various different realistic corpus sizes.

Issues encountered using LLMs: Refusal to create designs with very long titles, Repetitions and hallucinations when instructed to create multiple realistic misspellings for a word, Issues adhering to strict instructions for the nonrelevant design titles.

The method we settled on was to run all the components required for the search pipeline locally using Testcontainers. Canva already has great Testcontainer support for our service-orientated RPC architecture, which we use internally for running integration tests. We capitalized on this existing functionality, building a pipeline in which we combine externally supported containers for components such as ElasticSearch, with our own internal Testcontainers, run with an exact replica of our production configurations. We also run the ML models that support

our search pipeline locally, allowing engineers to experiment with different model variants.

For each test case, we create the required state containing all of the designs for that test case. Instead of generating actual Canva designs, we simplify the process by extracting and populating only the design data required by our search index. We then run the local search pipeline on this state with the test query and pass the results to our evaluation module to calculate recall and precision metrics.

Local Evaluation Pipeline:

![Figure from page 2](image.png)
