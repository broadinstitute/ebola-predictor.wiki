Let's go over a simple usage case in order to exemplify how all these stages work together.

**1) Model preparation.** This preliminary stage involves setting up the source data file, 
the variables to include in the predictor, restricting the data to a specific subset of 
interest, and a few other adjustments. 

The source dataset must be contained in a standard CSV file where each column holds a separate 
variable and each row represents a distinct data sample. The first row in the data file must 
contain the names of the variables stored in each column. The location of the data file must 
be indicated in the file _sources.txt_ inside the _data_ folder. This location can be relative 
or absolute, for example the default sources file simply points to a csv file already inside the
_data_ folder:

```
./data/data.csv
```

The list of variables to include in the predictive model are listed in the _variables.txt_
file:

```
OUT category
PCR float
TEMP float
DIARR category
AST_1 float
Cr_1 float
```

Each row in this file must contain two values separated by a space: the variable name (as 
it appears in first row of the CSV file), and the type. The supported types are category 
(for nominal or ordinal variables), and int and float (for numerical variables). The first 
row in the variables file *must* be response variable to predict, which must also be not 
only of category type, but also binary, and in particular adopting the values 1 and 0. 
This limitation currently applies to any other category variable to include in the model.

In order to restrict the application of the model to a subset of the entire data, ranges
can be defined on the variables. This ranges are set in the *ranges.txt* file:

```
DIAG category 1
AGE int 0,50
```

In this case, only rows where the DIAG category variable adopts the value 1 and AGE is 
between 0 and 50 will be used to construct the training and test sets.

As mentioned before, missing values can be handled by the pipeline using different methods
(see next section). However, it is required that the missing values in the source CSV file 
are identified by the "\N" string (backslash + N character).

Finally, some evaluation methods display labels for the two possible values of the outcome 
variable. These labels can be set in the labels.txt file as follows:

```
0 Discharged
1 Died
```


**3) Training the predictor.** Once a completed training set is constructed in the previous 
step, the desired Machine Learning predictor can be trained. The pipeline currently includes
three predictors: the [Decision Tree classifier](http://scikit-learn.org/stable/modules/tree.html) 
from [scikit-learn](http://scikit-learn.org/), the [Logistic Regression classifier](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) 
also from [scikit-learn](http://scikit-learn.org/), and a standard single-layer Neural Network. 
All are trained in a similar way. When using the default options, it is enough to do:

```bash
python dtree/train.py 
```
for the Decision Tree,

```bash
python lreg/train.py 
```

for the Logistic Regression, and

```bash
python nnet/train.py 
```

for the Neural Network. In all cases, the training set is expected to be located in *data/training-data-completed.csv*.
The parameters of the trained Logistic Regression, Decision Tree and Neural Network predictors 
are saved by default to *data/lreg-params*, *data/dtree-params*, and *data/nnet-params*, respectively.

Each predictor has several additional arguments. The Logistic Regression classifier:

```bash
python lreg/train.py [-h] [-t TRAIN] [-p PARAM] [-y PENALTY] [-d DUAL] [-c INV_REG]
                     [-f FIT_INTERCEPT] [-s INTERCEPT_SCALING] [-w CLASS_WEIGHT]
                     [-r RANDOM_STATE] [-l TOL]
```

In the case of the Decision Tree:

```bash
python dtree/train.py [-h] [-t TRAIN] [-p PARAM] [-c CRITERION] [-s SPLITTER]
                      [-maxf MAX_FEATURES] [-maxd MAX_DEPTH]
                      [-mins MIN_SAMPLES_SPLIT] [-minl MIN_SAMPLES_LEAF]
                      [-maxl MAX_LEAF_NODES]
```

In both cases the name of the training and parameter files can be customized with the 
-t and -p arguments, while the rest of the arguments affecting the Logistic Regression and 
the Decision Tree algorithms are documented in the corresponding scikit-learn documentation 
pages, [LogisticRegression](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html) 
and [DecisionTreeClassifier](http://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html).

The Neural Network allows to tweak several elements of the algorithm as well:

```bash
python nnet/train.py [-h] [-t TRAIN] [-p PARAM] [-l LAYERS] [-f HFACTOR] [-g GAMMA]
                     [-c CONVERGENCE] [-s] [-d]
```                

* -l , --layers: represents the number of hidden layers (default 1)
* -f, --hfactor: it is the factor used to calculate the number of nodes per hidden layer. 
  The calculation is hfactor * number of input variables (default 1)
* -g, --gamma: is the regularization coefficient, which penalizes large values of the
  Neural Network coefficients. This can help to reduce overfitting (default 0.002)
* -c, --convergence: is the threshold to stop the gradient minimization step in the 
  coefficient optimization (default 1E-5)
* -s, --show: shows the plot of the scores along the coefficient optimization path
* -d, --debug: debugs the gradient calculation by comparing the result of the analytical formula
  with the numerical estimation

**4) Testing the predictor.** A trained predictor is evaluated on the testing set, however
there are several measures that can be used to quantify its performance. The Logistic 
Regression, Decision Tree and the Neural Network predictors provide evaluation scripts:

```bash
python lreg/eval.py
python dtree/eval.py
python nnet/eval.py
```

which by default will use the default training and test set filenames from previous steps. 
The available options are the same in both cases:

```bash
eval.py [-h] [-t TRAIN] [-T TEST] [-p PARAM] [-m METHOD]
```

* -t, --train: name of training file (it is needed to determine the value ranges used for 
  normalization in the training step)
* -T, --test: name of testing file
* -p, --param: name of parameters file
* -m, --method: evaluation method. Must be one from the following: caldis, calplot, report, 
  roc, confusion, misses (default report)

The evaluation methods are briefly described below:

* caldis: [calibration and discrimination](http://blog.yhathq.com/posts/predicting-customer-churn-with-sklearn.html#calibration-and-descrimination) 
  calculations. Calibration quantifies how far is the frequency of positive outcomes from 
  the actual probability of those outcomes (so lower
  values are better), while the discrimination measures how far from the base probability 
  is the true frequency each output category (so higher values are better).  
* calplot: calibration plot and [Hosmer-Lemeshow test statistic](http://en.wikipedia.org/wiki/Hosmer%E2%80%93Lemeshow_test), 
  as computed by [preditABEL](http://www.genabel.org/PredictABEL/plotCalibration.html). 
  These measures allow to compare observed and predicted risks.
* report: [precision](http://en.wikipedia.org/wiki/Precision_and_recall), 
  [recall](http://en.wikipedia.org/wiki/Precision_and_recall) 
  (also called sensitivity) and [F1-scores](http://en.wikipedia.org/wiki/F1_score). These
  are standard measures in Machine Learning to characterize the performance of a binary
  classifier. A high precision means that the predictor yields few false 
  positives, while a high recall or sensitivity indicates that the is able to return most
  of positive outcomes (few false negatives). The F1-score is a weighted average of the 
  precision and recall.
* roc: [receiver operating characteristic curve](http://en.wikipedia.org/wiki/Receiver_operating_characteristic),
  represents the ratio of the [sensitivity](http://en.wikipedia.org/wiki/Sensitivity_and_specificity) 
  to the fall-out ([1-specificity](http://en.wikipedia.org/wiki/Sensitivity_and_specificity)), for
  different discrimination thresholds.
* confusion: [confusion matrix](http://en.wikipedia.org/wiki/Confusion_matrix), showing the
  counts of true positives, true negatives, false positives, and false negatives.
* misses: list of miss-classified elements (false positives, and false negatives) in the test set.

In all cases when the evaluation method generates a plot (calplot, roc), they are saved 
in pdf format in the *out* folder.

###Plotting

In addition to the plots generated by some of the evaluation methods (calplot, roc) and the
missingness plots from Amelia, the pipeline provides some additional graphical outputs to 
visualize the training and test sets and the parameters of the Decision Tree and Neural 
Network predictors.

* Scatterplot matrix of a data file:

```bash
python utils/scatterplot.py [-h] [data]
```

* Graph of Neural Network given parameters file:

```bash
python nnet/view.py [-h] [param]
```

* Graph of Decision Tree given parameters file:

```bash
python dtree/view.py [-h] [param]
```



###Batch Mode

Sometimes it could be useful to re-train the predictor several times, evaluate the performance
for each training round, and finally present an average evaluation. This is possible using 
the batch mode scripts: *init*, *train*, and *eval*. The *init* script generates as many 
training/test set pairs as specified, and applies a data completion method on the training set.
The *train* script will train a specific predictor using all the available training sets, and
will save the resulting parameters into separate files. Finally, the *eval* script runs one
evaluation method on all the parameters available for the selected predictor, and calculates
the average results. All these scripts are separate so costly steps (data imputation, model 
training) need to be run only once.

**1) Initialization.** This step involves generating the training/test sets, and completing 
the training data:

```bash
python init.py [-h] [-n NUMBER] [-s START] [-t TEST] 
               [-m METHOD] [data completion arguments]
```

* -n, --number: number of training/test pairs to generate
* -s, --start: starting id of first training/test pair. This can be useful when a previous
  init run was interrupted midway through, and we need to pick up where it stopped in order
  to reach a certain number of sets. When starting from zero, all existing training/test sets
  are removed.
* -t, --test: percentage of complete rows to build the test sets
* -m, --method: data completion method, must be the name of the scrip implementing the method
  (without the .py extension)
* data completion arguments: any argument that the data completion script is able to accept

For example, if we want to generate 20 training/test sets, starting from zero, using 60% of 
the complete rows for the test sets, and imputing missing values in the training data using 
10 imputed datasets from Amelia, then we would do:

```bash
python init.py -n 20 -s 0 -t 60 -m amelia num_imputed=10
```

All the Amelia arguments desribed earlier can be added to the init script using the name=value
syntax.

**2) Training.** The train script will train the selected predictor on each training file
generated in the previous step:

```bash
python train.py [-h] pred [predictor arguments]
```

* pred: name of the predictor to train (lreg for Logistic Regression, dtree for Decision Tree, 
nnet for Neural Network)
* predictor arguments: any argument accepted by the predictor, in the format name=value

For instance, in order to train the Decision Tree using the entropy criterion and 5 as 
max_depth we need:

```bash
python train.py dtree criterion=entropy max_depth=5
```

**3) Evaluation.** The evaluation step will run the selected evaluation method for all the
predictor parameters generated during training, using the corresponding test sets:

```bash
python eval.py [-h] [-p P] [-m M]
```
* -p, --predictor: name of the predictor to evaluate (lreg for Logistic Regression, dtree for Decision Tree, 
nnet for Neural Network)
* -m, --method: evaluation method. Must be one from the following: caldis, calplot, report, 
  roc, confusion, misses (default report)
