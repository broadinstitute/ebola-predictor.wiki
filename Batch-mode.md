**2) BATCH MODE**

It is often the case we need to get a sense of the overall performance of the predictor 
when generating many different copies of training/testing sets. This can be achieved by
the provided batch mode. The first step in the batch mode consists in generating a 
predetermined number of training/testing sets, and completing the training sets with the
imputation algorithm of choice. For instance, to generate 10 training/testing sets with 
amelia imputation, one would run:

```
python init.py -n 10 -s 0 -m amelia
```

The percentage of complete records to include in the testing set, as well as imputation 
arguments can be specified as well:

```
python init.py -n 10 -s 0 -t 70 -m amelia num_imputed=10
```

The training of the desired predictor on each of the generated training sets can be performed 
with:

```
python train.py nnet
```

One can pass the arguments to the predictor as follows:

```
python train.py nnet inv_reg=100
```

The evaluation over all testing sets and summary statistics can be obtained with the eval script:

```
python eval.py -p nnet -m report
```
