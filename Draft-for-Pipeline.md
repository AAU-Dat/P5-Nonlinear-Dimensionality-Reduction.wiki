Here  follows a draft of the pipeline that we will construct:


*Input*: MNIST dataset

**def load_mnist():**
- Option 1: load from MNIST where you receive a .tar file.[1]
- Option 2: load from Kaggle, where you receive a csv file.[2]


**def augment_mnist()**:
- Use augmentation techniques to expand MNIST. One could save those values in a csv file, and not use a database, because it is simple and fast.


**def clean_data():**
-  This is not relevant as far as I know. In this source [3] there were some missing values in the dataset, which meant that the job was to clean the data.
- Something that scikit has is $sklearn.preprocessing$ where one can scale the data. Some of the scaling methods I've seen were MinMax and Standard [4]
- Something around cardinality could be used [3]. I have not read that or know much more about it, but one could check the source and see if it is usable in our case
- Removing collinearity. Again [3]


**def dimension_reduction():**
- Here we apply the dimensionality reduction method. It will be for both linear and nonlinear. It will be recommended to make a function for each method.


**def plot_data():**
- This function can be divided into several functions, or just be a function that will be used in other functions
- Plotting work: histogram, density plot, data plot(points on the graph), dimensionality reduction plot, machine learning model plot, confusion matrix plot
- The plots can be used in the report to further prove points/provide insights


**def build_model**():
- We build the linear regression model
- We can also evaluate it in the same function


**def pipeline_output()**:
- I don't fully know what we need in the end, I just assume that getting the accuracy score/ the results from the learning model + before and after the transformations. Having too many plots might be a bad idea(also taking in consideration the fact that we have linear and nonlinear method + model), but who knows


**def train_cnn():**
- Relevant for later use. One can use libs such as tensorflow, theano or tensorflow.


Refs:
[1] http://yann.lecun.com/exdb/mnist/
[2] https://www.kaggle.com/competitions/digit-recognizer/data?select=test.csv OR https://www.kaggle.com/datasets/oddrationale/mnist-in-csv

[3] https://towardsdatascience.com/building-an-automated-machine-learning-pipeline-part-one-5c70ae682f35


[4] https://scikit-learn.org/stable/modules/classes.html#module-sklearn.preprocessing
