##Advanced: implementing custom modules

New data imputation and machine learning algorithms can be added to the pipeline by 
providing the corresponding scripts. These scripts need to follow a few coding conventions
so they can be integrated into the pipeline properly.

###Custom data imputation scripts

They need to be placed inside the *utils* folder. They requirement is that they need to have
a *process(in_filename, out_filename)* method which at least accepts two arguments: the name
of the input file holding the original training set, and the name of the output file where
the completed dataset will be stored:

```python
# Template for data imputation script

import argparse

def process(in_filename, out_filename):
    print "Imputing missing data in",in_filename
    print "Saving imputed data to",in_filename
    
if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument('-i', '--input', nargs=1, default=["./data/training-data.csv"],
                        help="name of input training file")
    parser.add_argument('-o', '--output', nargs=1, default=["./data/training-data-completed.csv"],
                        help="name of completed training file")
    args = parser.parse_args()
    process(args.input[0], args.output[0])
```