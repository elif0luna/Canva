# Magic Layout and Switch

[Original PDF](Magic_Layout_and_Switch.pdf)

Magic Layouts inspire users with layout alternatives to their current design, while preserving the design content and its meaning. Magic Switch transforms designs from one type to another, preserving the key message and components.

individual lines or shapes might not immediately suggest a table, but collectively, they form the design component that is clearly perceived as a table. We call these elements that are not explicitly grouped by users implicit groups.

The detection model takes the rasterized image and design element information (for example, positions and types) as inputs, runs the computer vision model to detect bounding boxes of specific implicit groups, and uses the element-level decoder to identify each element that belongs to the detected groups.

![Figure from page 1](image.png)

For the computer vision model, we chose a straightforward open-sourced Vision Transformer model architecture. This encoder-only model has a set-based global loss. The Vision Transformer model captures the surrounding context of the sparse design, is compact with about 30M parameters and a file size of 25MB, and has an average inference time of around 70ms.

For model training, we use data from Canva's template libraries for both training and evaluation. We developed an in-house annotation tool to label immutable implicit groups in the dataset.

we use polygons wrapped around non-transparent pixels of the element. The extraction of element polygons, developed in-house in Canva based on the Gift Wrapping Algorithm, provides a more precise location of each element on the design raster and enables more accurate element decoding from the detected objects.

For uploading a design raster: We converted the design raster to JPEG format, which uses lossy compression and significantly reduces data size for typical designs compared to PNG format. We also ensured that we trained our model on images with JPEG compression artifacts. On the client side, we set the image quality to medium when converting the raster to image bytes for the request payload (canvas.toDataURL("image/jpeg", 0.5)).

Our designs typically have large dimensions, such as 1920x1080. To further reduce image size, we rasterized the designs to a quarter of their original size at most, depending on the size of the original image. This minimized the image payload without compromising the performance of the computer vision model. We also needed to scale the detected object bounding boxes back to the original dimensions before decoding the individual elements.

To make the object detection model more robust, we incorporated various data augmentation techniques in our training dataset for model training. In addition to the standard practices in computer vision, such as rotation, crop, zoom-out, and flip, we developed an in-house template-fusion augmentation, which places an annotated object into a completely different context. We took a sample of template pages and identified images that we could replace with something like a diagram. Replacing those images, we randomly fused our annotated implicit groups with diverse templates. This template-fusion mechanism further augments our training data and enhances the model’s robustness.
