#Overview
Guidelines for adding new MLeap transformers that have a corresponding Spark transformer.

For adding custom transformers, look here (to-add).

### Required Classes

####mleap-core

Create a case class that implements the `createTransformFunc` or `transform` method of the spark transformer. The case class should have the `apply` method that executes the transformer.

Note 1: Spark transformers that have inputs/outputs of `Seq[]` should be implemented with `Array[]` instead. 

####mleap-runtime/transformer
Allows you to execute your transformer on a LeapFrame.

Create a case class with a `transform` method that takes a:
* `uid`:
* `inputCol`:
* `outputCol`:
* `model`:

####mleap-runtime/serialization

Serialization classes for MLeap transformers.

Make sure to add the `opName` to `Bundle.BuiltinOps`

####mleap-spark/bundle
Serialization classes for transformer based machine learning models. You'll need to implement an `Op` object that serializes your transformer.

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