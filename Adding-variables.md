New variables defined as a function of some existing variables can be added to the dataset, by providing a custom Python code defining the relationship. The utility script add_var takes this code as input and generates a new datafile augmented with the additional variable:

```bash
add_var.py [-h] [-i INPUT] [-o OUTPUT] [-s SCRIPT]
```

* -i, --input: File containing input data file
* -o, --output: File containing output data file
* -s, --script: Python script implementing calculation of new variable

The script implementing the new variable must follow a certain number of conventions, a fully commented template is provided in [scripts/template.py](https://github.com/broadinstitute/ebola-predictor/blob/master/scripts/template.py).

