## Plotting rankings

The output of the rank_models.py script is a file that stores a ranking of a group of predictive models, defined by the input variables and the prediction algorithm. The average F1-score of the model and the standard deviation is also available:

```text
202/3066 ./models/169 scikit_lreg PCR,TEMP,Cr_1,HRATE,DIARR 0.89625 0.11363146826
203/3066 ./models/423 nnet PCR,TEMP,AlkPhos_1,Cr_1,HRATE,DIARR,VOMIT 0.89625 0.11363146826
204/3066 ./models/423 scikit_lreg PCR,TEMP,AlkPhos_1,Cr_1,HRATE,DIARR,VOMIT 0.89625 0.11363146826
205/3066 ./models/468 scikit_lreg PCR,TEMP,AST_1,AlkPhos_1,Cr_1,TCo2_1,DIARR,WEAK 0.896242063492 0.13249130096
206/3066 ./models/81 nnet PCR,AST_1,Cr_1,DIARR 0.895964285714 0.144760004859
```

This information can be parsed by the ranking_scatter.py script to generate a scatter plot from it:

```bash
ranking_scatter.py  [-h] [-mode INDEX_MODE] [-rank RANKING_FILE]
                         [-pdf PDF_FILE] [-extra EXTRA_TESTS]
                         [-pred PRED_FILE] [-count COUNT_FILE] [-op OPACITY]
                         [-col COLUMNS] [-r RADIUS] [-x EXCLUDE]
```

* -mode, --index_mode: The indexing mode used to group data points, either PRED (predictor) or IMP (imputation). In the predictor mode, the models are grouped by the predictor algorithm, while in the imputation mode, the are grouped by the imputation algorithm, which needs to be indicated in the path of the model data.
* -rank, --ranking_file: The ranking file generated with rank_models.py
* -pdf, --pdf_file: The output pdf file with the resulting scatter plot.
* -extra, --extra_tests: Additional strings used as extra test to include a model in the scatter plot, these are searched in the model's path.
* -pred, --pred_file: A clean up version of the ranking is saved into this file in tsv format.
* -count, --count_file: This file contains the counts each input variable appears in all the ranked models.
* -op, --opacity: Opacity of data points (between 0 and 255)
* -col, --columns: Number of label columns, 0 for no labels
* -r, --radius: Radius of data points, if 0 the radius is proportional to the number of variables in the model.
* -x, --exclude: List of predictors to exclude from plots


This script needs the files predictors.txt, imputation.txt, and alias.txt in the data folder

When many models are generated using the batch mode or the job submission system, where each model corresponds to a different selection of algorithm parameters or a different selection of input variables, it is useful to generate plots that give an idea of how these models compare with each other in terms of various performance measures. The pipeline provides an number of scripts to generate these kind of plots.

### Ranking models

The ranking_scatter script is useful to generate a scatter plot representation of a large ensemble of models generated using the batch mode, either locally or through LSF jobs.


* PREDICTORS mode

```bash
python utils/ranking_scatter.py -mode PRED -rank out/ranking-pcr.txt -pdf out/ranking-pcr.pdf
```

* IMPUTATION mode
```bash
python utils/ranking_scatter.py -mode IMP -rank out/ranking-imputation-pcr.txt -pdf out/ranking-imputation-pcr.pdf -extra df10,t50 -r 30 -col 3
```

### Ranking ROC

How to use ranking_roc.py

### Aggregated ROC curve

How to use aggregated_roc.py
