**1) SINGLE TRAINING/TESTING RUN**

create training/testing sets, impute missing values, train predictor,
evaluate predictor:

```
python utils/makesets.py
```

The percentage of complete records used in testing set can be specified with the -p argument:

```
python utils/makesets.py -p 70
```

Then, we need to impute the missing values. The options are: 

* list-wise deletion: removes a record if it contains any number of missing values. If there
are no missing values, it effectively acts as a copy operation.

* mean imputation: it calculates the mean value in each variable separately, and replaces 
the missing values with the means

* amelia: hybrid EM with bootstrap

* Hmisc: chained-equation using predicted mean matching or regression imputation

* MICE: chained-equation (and potential NINR models)

list-wise and mean imputation are not recommended, however list-wise should be used when
there are no missing values since it operates as a copy:

```
python utils/listdel.py
```

Amelia, Hmisc and MICE are run in a similar way:

```
python utils/amelia.py
python utils/mice.py
python utils/hmisc.py
```

Amelia, hmisc, and MICE have optional arguments that are different between them, but all 
allow to specify the number of imputed data frames that are combined to generate a
single training set:

```
python utils/amelia.py --num_imputed 10
python utils/mice.py --num_imputed 10
python utils/hmisc.py --num_imputed 10
```

This number is 5 by default.

After imputing missing values, the model training phase is executed by running the train 
script available in each predictor:

```
python nnet/train.py
python lreg/train.py
python scikit_lreg/train.py
python scikit_dtree/train.py
python scikit_randf/train.py
python scikit_svm/train.py
```
Each predictor has unique options, calling the train script with the -h argument will show
all the options.

```
python nnet/train.py -h
python nnet/train.py -r 100
```

Finally, evaluation is conducted with the eval script available for each predictor. The 
evaluation metric needs to be specified with the -m argument, which accepts the following
options: caldis, calplot, report, roc, confusion, misses:

```
python nnet/eval.py -m report
```
