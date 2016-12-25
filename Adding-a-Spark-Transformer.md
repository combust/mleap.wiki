#Overview
This section discusses how to add MLeap support for an existing Spark transformer. The example below walks through the steps of implementing support for the Imputer transformer.

We'll also be adding documentation on how to add custom transformers, but for now you can refer to the [OneHotEncoder](https://github.com/combust-ml/mleap/blob/master/mleap-spark/src/main/scala/org/apache/spark/ml/mleap/feature/OneHotEncoder.scala), which needed a custom implementation.

## Process 

Implementing MLeap support for an existing Spark transformer is a 5 step process:

1. Build the core model - the actual logic of the model (ml.combust.mleap.core):
 * Feature
 * Clustering
 * classification 
 * regression 

2. Build an MLeap transformer around the model - this takes in the data frame and outputs a new one with the transformed fields(ml.combust.mleap.runtime.transformer)

3. Implement Bundle.ML serialization for MLeap model/transformer (ml.combust.mleap.bundle)

4. Implement Bundle.ML serializer for the Spark model/transformer

5. Make sure to add your MLeap/Spark serialization Ops to the reference.conf files


### Detailed Process

####1. Core Model

Create a case class that implements the `createTransformFunc` or `transform` method of the spark transformer. The case class should have the `apply` method that executes the transformer.

Naming convention: the case class should be called <Spark Transformer Name>Model.

Code attribution: If you are borrowing the model code from Spark, make sure to attribute the source code with a `@SparkCode` url annotation.

Note 1: Spark transformers that have inputs/outputs of `Seq[]` should be implemented with `Array[]` instead. 

####2. Build the MLeap transformer around the model

The MLeap transformer allows you to execute your transformer on a LeapFrame. This process actually operates on something called a TransformBuilder, which is just an abstraction over the transformation process that allows you to transform over any data structure.

Create a case class with a `transform` method that takes a:
* `uid`:
* `inputCol`:
* `outputCol`:
* `model`:

Then override the `exec` method to pass your data into the model.

####3. Implement Bundle.ML serialization for MLeap

Serialization classes for MLeap transformers are located in mleap-runtime (ml.combust.mleap.bundle) and should be named <Spark Transformer Name>Op.

The Op extends something called an OpNode, that requires you to specify the MLeapContext, MLeap Transformer and MLeap Transformer Model.

Hint, if you're using intelliJ, you can quickly select members to implement using a shortcut (Command + I by default).

When implementing the opName of the Model, make sure to add the `opName` to `Bundle.BuiltinOps`

####4. Implement Bundle.ML serializer for the Spark
Serialization classes for Spark transformers are located in mleap-spark and should be named <Spark Transformer>Op. 

The Op also extends OpNode, but now you have to specify specify the SparkBundleContext, Spark Transformer and Spark Transformer Model (a lot of times the same as the Spark Transformer).

Some useful notes:
* The `opName` should be the same as the op name from mleap-runtime/serialization.
* The `store` method of `Model` is just the `{ model }` it self. No need to implement/reimplement anything.
* The `load` method of `Model` should just set the `uid` to `""`


####mleap-spark/mleap
Extensions to spark that include a few `mllib` transformers that aren't include in `ml`. Currently, these include:
* OneVsRest
* SVM
* OneHotEncoder

####update registries
Make sure to add your transformer to:
* MLeapRegistry
* SparkRegistry

### Test Classes
Tests should use `FunSpec` and should test the `apply` method in the transformer.
* mleap-core: 