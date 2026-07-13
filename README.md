\# Flower Recognition Model



A simple image classification project that recognizes different flower species using \*\*Google Teachable Machine\*\* and \*\*TensorFlow Keras\*\*. Then tested in \*\*Google Colab\*\* to classify a flower image.



\---



\# Step 1 — Collect the Training Images



The first step was collecting images for each flower class that would be used to train the model.



The three classes are:



\- Lily of the Valley

\- Peonies

\- Lilies



| Lily of the Valley | Peonies | Lilies |

|:------------------:|:-------:|:------:|

| !\[](Images/lilyOfTheValley.jpeg) | !\[](Images/peonies.jpeg) | !\[](Images/lilies.jpeg) |



\---



\# Step 2 — Train the Model Using Teachable Machine



After collecting the images, the \*\*Teachable Machine\*\* website was used to create an Image Project.



The collected images were uploaded into their corresponding classes, and the model was trained using the platform's default training settings.



\---



\# Step 3 — Export the Trained Model



Once the training process was completed, the model was exported using:



\*\*TensorFlow → Keras\*\*



This generated the following files:



\- keras\_model.h5

\- labels.txt



These files are required to run the trained model outside of Teachable Machine.



\---



\# Step 4 — Test the Model in Google Colab



The exported model was then tested using \*\*Google Colab\*\*.



The following files were uploaded:



\- keras\_model.h5

\- labels.txt

\- A flower image for testing



The Python code provided by \*\*Teachable Machine\*\* was then used to load the model and perform image classification.



| Test Image |

|:----------:|

| !\[](aFlower.jpeg) |



\---



\# Step 5 — Prediction Result



The model successfully identified the flower in the test image.



The prediction classified the image as \*\*Lily of the Valley\*\*, which matches the actual flower shown in the test image, demonstrating that the model performed correctly.



!\[](Images/Output.png)



\---



\# Technologies Used



\- Google Teachable Machine

\- TensorFlow Keras

\- Google Colab

\- Python



