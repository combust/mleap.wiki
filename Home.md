## MLeap For Spark

MLeap deploys Spark ML (and some MLlib) transformers and pipelines to production without a Spark Context.

## MLeap For Scikit-Learn

MLeap extends scikit-learn's functionality to be able to serialize and deploy scikit transformers, pipelines and feature unions without any dependencies on scikit (numpy, scipy, c++ libraries). It also serializes transformers and pipelines as Spark, so you can load and deploy your scikit pipelines on Spark infrastructure with a few lines of code.

## Tutorials

* [Serializing a Spark ML Pipeline and Serving with MLeap](https://github.com/combust-ml/mleap/wiki/Serializing-a-Spark-ML-Pipeline-and-Scoring-with-MLeap)
* [Setting up a Spark 2.0 notebook with MLeap and Toree](https://github.com/combust-ml/mleap/wiki/Setting-up-a-Spark-2.0-notebook-with-MLeap-and-Toree)
* [Setting up PySpark 2.0 notebook with MLeap and Toree](https://github.com/combust-ml/mleap/wiki/Setting-up-a-Spark-2.0-notebook-with-MLeap-and-Toree)
* [Setting up Scikit-Learn with MLeap](https://github.com/combust-ml/mleap/wiki/Setting-up-a-Scikit-Learn-notebook-with-MLeap-and-Jupyter)


## Demos
* [ML Pipelines with AirBnb data - Scala](https://github.com/combust-ml/mleap-demo/blob/master/notebooks/airbnb-price-regression.ipynb)
* [ML Pipelines with AirBnb data - PySpark](https://github.com/combust-ml/mleap-demo/blob/master/notebooks/PySpark%20-%20AirBnb.ipynb)
* [ML Pipelines with Lending Club data - Scala](https://github.com/combust-ml/mleap-demo/blob/master/notebooks/lending-club-classifier-demo.ipynb)

## Supported Transformers

### Features

| Transformer        | Spark           | Scikit-Learn  | TensorFlow |
| ------------- |:-------------:| -----:| -----:|
| Binarizer       | x | x |  |
| BucketedRandomProjectionLSH | | | |
| Bucketizer       | x |   |  |
| ChiSqSelector | x |  |  |
| CountVectorizer       | x |   |  |
| DCT | | | |
| ElementwiseProduct       | x | x |  |
| HashingTermFrequency   | x | x |  |
| IDF | | | |
| Imputer   | x | x |  |
| Interaction   | x | x |  |
| LSH |  |  |  |
| MaxAbsScaler   | x |   |  |
| MinHashLSH | | | |
| MinMaxScaler   | x | x |  |
| Ngram   | x |   |  |
| Normalizer   | x |   |  |
| OneHotEncoder   | x | x |  |
| PCA   | x | x |  |
| QuantileDiscretizer | x |  |  |
| PolynomialExpansion   | x | x |  |
| ReverseStringIndexer   | x | x |  |
| StandardScaler   | x | x |  |
| StopWordsRemover   | x |   |  |
| StringIndexer   | x | x |  |
| Tokenizer   | x | x |  |
| VectorAssembler   | x | x |  |
| VectorIndexer | | | |
| VectorSlicer | | | |
| WordToVector | | | |

### Classification

| Transformer        | Spark           | Scikit-Learn  | TensorFlow |
| ------------- |:-------------:| -----:| -----:|
| DecisionTreeClassifier       | x | x |  |
| GradientBoostedTreeClassifier   | x |  |  |
| LogisticRegression       | x | x |  |
| LogisticRegressionCv       | x | x |  |
| NaiveBayesClassifier       | x |  |  |
| OneVsRest       | x |  |  |
| RandomForestClassifier       | x | x |  |
| SupportVectorMachines       | x | x |  |
| MultiLayerPerceptron | x |  |  |

### Regression

| Transformer        | Spark           | Scikit-Learn  | TensorFlow |
| ------------- |:-------------:| -----:| -----:|
| AFTSurvivalRegression | x |  |   |
| DecisionTreeRegression       | x | x |  |
| GeneralizedLinearRegression | x |  |  |
| GradientBoostedTreeRegression   | x |  |  |
| IsotonicRegression | x |  |  |
| LinearRegression       | x | x |  |
| RandomForestRegression   | x | x |  |


### Clustering

| Transformer        | Spark           | Scikit-Learn  | TensorFlow |
| ------------- |:-------------:| -----:| -----:|
| BisectingKMeans       | x |  |  |
| GaussianMixtureModel   | x |  |  |
| KMeans       | x |  |  |
| LDA       |  |  |  |

### Extensions
| Transformer        | Spark           | Scikit-Learn  | TensorFlow | Description |
| ------------- |:-------------:| -----:| -----:|:-----|
| MathUnary       | x | x |  | Simple set of unary mathematical operations |
| MathBinary   | x | x |  | Simple set of binary mathematical operations |

### Recommendation
| Transformer        | Spark           | Scikit-Learn  | TensorFlow |
| ------------- |:-------------:| -----:| -----:|
| ALS       |  |  |  |

### Linear Algebra

* CholeskyDecomposition