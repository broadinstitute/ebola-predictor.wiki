Exhaustive model generation can take a long time on a single machine, so a job generation/
launching system is provided to run these tasks on HPC clusters using [LSF](http://www-03.ibm.com/systems/platformcomputing/products/lsf/).

As a preparation step, clean all previous job files:

```
python clean.py -j
```

The first step consists in adding all variables in data/variables-master.txt. If one
variable is to be kept constant, the star character can be added at the end of the line for
that variable.

Then, run the gen_jobs.py script with the sizes of models to use:

```
gen_jobs.py -s 2-5 -c 5
```

The range of model sizes is is given in the argument -s, while -c indicates how many
models to "clump" together in each job.

```
run_jobs.py lsf
```

In order to see how the job submission commands would look like, but without actually submitting 
them, we can use the debug mode:

```
run_jobs.py debug
```

And to run them locally

```
run_jobs.py local
```

Each job will operate on the corresponding variables generated with gen_jobs, and will
use the configuration set in the job.cfg file

To get a ranking of all the models and predictors for each model, the rank_models script
will go through each folder and parse the report files and sort the predictions based on 
their F1-scores:

```
rank_models.py
```

As earlier, a custom location can be used to store the models and output files. This needs to 
be set in the job.cfg file so each job will save its data to the corresponding model folder,
as well as an argument to run_jobs and rank_models:

```
run_jobs.py -B /Users/andres/Temp/test/ debug
rank_models.py -B /Users/andres/Temp/test/
```
