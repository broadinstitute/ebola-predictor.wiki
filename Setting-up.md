###Basic concepts

The pipeline roughly involves four stages: defining predictive model, constructing training 
and test sets, fitting the desired predictor using the training set, and evaluating the 
predictor on the test set. The pipeline includes a number of built-in predictors (Logistic 
Regression, Decision Tree, and Neural Network classifiers), but additional predictors can 
be added to it by following a few coding conventions. 

Because missing values is a typical problem in survey and health data, the pipeline allows 
to "complete" an incomplete training set by using a variety of methods. Some of them are 
already built into the pipeline, but additional methods can be implemented also by following
a number of conventions.




###Dependencies

The pipeline has been tested on Python 2.7.5. The basic dependencies are the following Python
packages:

* [numpy](http://www.numpy.org/)
* [pandas](http://pandas.pydata.org/)
* [matplotlib](http://matplotlib.org/)
* [scikit-learn](http://scikit-learn.org/)

Additional dependencies:

* The amelia script and the calplot evaluation method require [R](http://www.r-project.org/) 
and [RPy2](https://pypi.python.org/pypi/rpy2), and the [Amelia](http://cran.r-project.org/web/packages/Amelia/index.html) 
and [PredictABEL](http://cran.r-project.org/web/packages/PredictABEL/index.html) packages for R, respectively.
* The view script in the Decision Tree requires the python package [pydot](https://pypi.python.org/pypi/pydot), 
as well as [GraphViz](http://www.graphviz.org/) installed in the system.

One way to install all dependencies is to use one of the Python scientific software collections that are now available.
The pipeline has been tested with [Anaconda](https://store.continuum.io/cshop/anaconda/) from [Continuum Analytics](http://continuum.io/).
