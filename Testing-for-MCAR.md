In order to apply Multiple Imputation methods such as Amelia or MICE, the missing entries in the data should be distributed at random, ideally without depending either on the observed or the missing values. When this happens the data is said to satisfy the [MCAR (Missing Completely at Random) condition](http://missingdata.lshtm.ac.uk/index.php?option=com_content&view=category&id=40:missingness-mechanisms&Itemid=96&layout=default), which can be checked using several R packages. The pipeline provides a script, check_mcar, that interfaces with two functions:

* LittleMCAR in the [BaylorEdPsych package](http://cran.r-project.org/web/packages/BaylorEdPsych/)
* TestMCARNormality in the [MissMech package](http://cran.r-project.org/web/packages/MissMech/)

The script can be called with the following options:

```bash
check_mcar.py [-v VAR_FILE] [-p PVALUE] [-t TEST]
```

* -v VAR_FILE, --var_file VAR_FILE
                        File containing list of variables to consider in the
                        test
* -p , --pvalue: Threshold P-value for the test statistic (0.05 as default)
* -t , --test: Test type little for LittleMCAR, hawkins for TestMCARNormality

An example of use would be:

```bash
python utils/check_mcar.py -v data/variables-profile.txt -t hawkins
```
