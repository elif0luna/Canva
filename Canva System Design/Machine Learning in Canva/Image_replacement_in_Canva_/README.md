# Image replacement in Canva

[Original PDF](Image_replacement_in_Canva_.pdf)

![Page 1 preview](image.png)

Image replacement is a textbook application for reverse image search. This kind of application needs to take an input image and respond with the most similar-looking images in the database. First in the similarity hierarchy is the image subject. Secondly, there are finer-grained details like color and tone. Third is the image aspect ratio. In a template, if you want to swap out an image with a 3:4 aspect ratio, you want another image with the same ratio.

An option was to search images using a text-to-image search. This search typically matches images by their metadata and describes the existing search pipeline at Canva. This wasn't appropriate for our use case because although metadata often retains key features such as subject, it doesn't capture nuanced visual features like the number of subjects, key colors, and image emotion.

Visually representing an image as a high-dimensionality vector, otherwise known as image embeddings. We picked 5 high-performing models to experiment with and finally settled with DINOv2 trained on LVD-142M dataset. Now that we knew we wanted to use image embeddings, we had to decide on the vector database approach because that's the best way to store and query high-dimensionality vectors. we can interact with an external vector database in much the same way as a typical persistence solution, updating in real-time with any media library changes at a much cheaper cost. Support for metadata fields and field filtering is also possible, which is crucial for operations like filtering on image aspect ratio.

we can integrate the feature into the Template Assistant, which is the menu we show to Canva's template designers. A design is linted for violating media and highlighted, and the top 8 similar images are displayed to designers. Upon selection, similar images are swapped out with the image in the frame. We can forward the design for human review and republishing back into the template library, creating a human-in-the-loop system for quality control.
