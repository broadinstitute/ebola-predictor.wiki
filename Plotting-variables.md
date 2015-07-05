A first step in the modeling process is to examine the input factors and their relationships with the response variable to be predicted. Two utility scripts can be used to help in this process: var_stats.py and var_plots.py. 

The var_stats.py script calculates the P-value for the association between the response variable and each of the input variables. For binary categorical variables, it uses the [Fisher exact test](http://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.fisher_exact.html) from Scipy, while for numerical variables, it uses the the [T-test for the mean of two samples](http://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html). 

```bash
var_stats.py [-h] [-v VAR_FILE] [-o OUT_FILE]
```

* -v, --var_file: It is the file with list of variables to include in the tests. The first variable in this list is regarded as the response variable all others are compared agains
* -o, --out_file: A TSV file where the P-values from the Fisher test and T-test are saved to. This file is used in the plotting stage.

The var_plots.py script generates plots to help characterize the relationship between the response variable and each one of the input variables. Since the response is assumed to be binary, the script generates two type of plots: [barplots](http://stanford.edu/~mwaskom/software/seaborn/generated/seaborn.barplot.html) when comparing the response with another categorical variable, and [boxplots](http://stanford.edu/~mwaskom/software/seaborn/generated/seaborn.factorplot.html) when the second variable is numerical. The P-values from var_stats are added to the labels of the plots, so they need to be run in consecutive order, var_stats first and var_plots second.

```bash
var_plots.py [-h] [-v VAR_FILE] [-p PVALUE_FILE
```

* -v, --var_file: File containing list of variables to consider in the test
* -p , --pvalue_file: File containing the p-value for each variable, generated with var_stats

For example, if all the variables were located in data/variables-master-all.txt, then we could run:

```bash
python utils/var_stats.py -v data/variables-master-all.txt
python utils/var_plots.py -v data/variables-master-all.txt
```

in order to generate the P-values and then the plots.