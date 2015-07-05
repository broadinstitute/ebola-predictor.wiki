The [MINE package](http://www.exploredata.net/) implementing the [Maximal Information Coefficient](https://en.wikipedia.org/wiki/Maximal_information_coefficient) (MIC) can be run using the run_mine.py script on a group of variables in the data. The arguments of the script are the following:

```bash
run_mine.py [-h] [-vf VAR_FILE] [-cv COMPLETE_VALUES] [-exp EXPONENT] [-c CLUMPS]
```

* -vf, --var_file: File containing variables to rank
* -cv, --complete_values: Percentage of the records with data for a variable to be included
* -exp, --exponent: The exponent determining the number of allowed cells
* -c, --clumps: Determines by what factor clumps may outnumber columns

The exponent and clumps arguments are specific to the MIC algorithm are explained in detailed in the [MINE website](http://www.exploredata.net/).

The first entry in the variable file is used to compare all the other variables against. The output of the MIC calculation is saved to the root of the predictor folder, as a Results.csv and Status.txt files.