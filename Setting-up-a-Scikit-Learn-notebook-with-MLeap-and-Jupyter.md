# Setting up a Spark 2.0 notebook with MLeap an Toree

## Install Jupyter and Toree

We are going to assume you already have the following installed:

1. Python 2.x
2. Docker (required to install Toree)

### Install Jupyter

```python
virtualenv venv

source ./venv/bin/activate

pip install jupyter
```

### Build and install Toree

You can skip this step if you're only running python. 

Otherwise, clone master into your working directory from Toree's [github repo](https://github.com/apache/incubator-toree/blob/master/README.md).

For this next step, you'll need to make sure that docker is running.

```bash
$ cd incubator-toree

$ make release

$ cd dist/toree-pip

$ pip install .

SPARK_HOME=<path to spark> jupyter toree install
```

### Install MLeap

First, clone MLeap master into your working directory from our [github repo](https://github.com/combust-ml/mleap).

Then activate your virtual environment and install mleap:
```python
virtualenv venv

source ./venv/bin/activate

cd mleap/python

python setup.py install
```