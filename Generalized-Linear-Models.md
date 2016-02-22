###Calculating Optimistic-corrected AUC for GLMs

**1)** The script bootrun.sh needs to be placed in the ebola-predictor folder and it is
run as follows:

```bash
./run.sh nf nb
```

where nf is the number of imputed frames and nb the number of bootstrap samples.

**2)** The output of these tests for different sets of input variables (data/variables.txt) and
number of imputed frames are stored in prc-res.txt and nopcr-res.txt, i.e.:

```bash
./run.sh 5 100 > pcr-res.txt
```

**3)** Use gentables.py to convert the txt files into csv files with averages

**4)** Generate error bar plots with optimpf.py