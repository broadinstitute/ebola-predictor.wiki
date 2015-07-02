###Custom predictors

New predictors need to have their own folder, and at least two scripts inside their folder, 
train.py and eval.py, which should implement the training and testing stages. Templates for
these scripts are provided below:

```python
# Template for predictor training script

import argparse

# Predictor prefix
def prefix():
    return "pred"

# Predictor full name
def title():
    return "Predictor"

def train(train_filename, param_filename):
    print "Training..."

if __name__ == "__main__":
    parser.add_argument("-t", "--train", nargs=1, default=["./data/training-data-completed.csv"],
                        help="File containing training set")
    parser.add_argument("-p", "--param", nargs=1, default=["./data/pred-params"],
                        help="File contaning predictor parameters")
    args = parser.parse_args()
    train(parser.train[0], parser.param[0])
```

```python
# Template for predictor evaluation script

import os, argparse
sys.path.append(os.path.abspath('./utils'))
from evaluate import design_matrix, run_eval, get_misses

# Predictor prefix
def prefix():
    return "pred"

# Predictor full name
def title():
    return "Predictor"

def pred(test_filename, train_filename, param_filename):
    X, y = design_matrix(test_filename, train_filename)

    # Need to compute the probability of output = 1 for each row of the design matrix:
    probs = []
    for i in range(0, len(X)):
        probs.extend(random.random() for x in X[i,1:]]) # Dummy calculation

    return probs, y

# Prints and returns the output of the evaluation
def eval(test_filename, train_filename, param_filename, method, **kwparams):
    X, y = design_matrix(test_filename, train_filename)
    
    # Need to compute the probability of output = 1 for each row of the design matrix:
    probs = []
    for i in range(0, len(X)):
        probs.extend(random.random() for x in X[i,1:]]) # Dummy calculation
    
    return run_eval(probs, y, method, **kwparams)
    
# Prints miss-classifications, returns indices
def miss(test_filename, train_filename, param_filename):
    fn = test_filename.replace("-data", "-index")
    meta = None
    if os.path.exists(fn):
        with open(fn, "r") as idxfile:
            meta = idxfile.readlines()

    X, y, df = design_matrix(test_filename, train_filename, get_df=True)
    
    # Need to compute the probability of output = 1 for each row of the design matrix:
    probs = []
    for i in range(0, len(X)):
        probs.extend(random.random() for x in X[i,1:]]) # Dummy calculation
    
    indices = get_misses(probs, y)
    for i in indices:
        print "----------------"
        if meta: print "META:",",".join(lines[i].split(",")).strip()
        print df.ix[i]
    return indices

def evaluate(test_filename, train_filename, param_filename, method):
    # Average calibrations and discriminations
    if method == "caldis":
        eval(test_filename, train_filename, param_filename, 1)
    # Plot each method on same calibration plot
    elif method == "calplot":
        eval(test_filename, train_filename, param_filename, 2, test_file=test_filename)
    # Average precision, recall, and F1 scores
    elif method == "report":
        eval(test_filename, train_filename, param_filename, 3)
    # Plot each method on same ROC plot
    elif method == "roc":
        eval(test_filename, train_filename, param_filename, 4, pltshow=True)
    # Average confusion matrix
    elif method == "confusion":
        eval(test_filename, train_filename, param_filename, 5)
    # Method not defined:
    elif method == "misses":
        miss(test_filename, train_filename, param_filename)
    else:
        raise Exception("Invalid method given")

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument('-t', '--train', nargs=1, default=["./data/training-data-completed.csv"],
                        help="Filename for training set")
    parser.add_argument('-T', '--test', nargs=1, default=["./data/testing-data.csv"],
                        help="Filename for testing set")
    parser.add_argument('-p', '--param', nargs=1, default=["./data/pred-params"],
                        help="Filename for predictor parameters")
    parser.add_argument('-m', '--method', nargs=1, default=["report"],
                        help="Evaluation method: caldis, calplot, report, roc, confusion, misses")
    args = parser.parse_args()
    evaluate(args.test[0], args.train[0], args.param[0], args.method[0])
```
