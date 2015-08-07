## Plotting rankings

The output of the rank_models.py script is a file that stores a ranking of a group of predictive models, defined by the input variables and the prediction algorithm. The average [F1-score](https://en.wikipedia.org/wiki/F1_score) of the model and the standard deviation is also available:

```text
...
202/3066 ./models/169 scikit_lreg PCR,TEMP,Cr_1,HRATE,DIARR 0.89625 0.11363146826
203/3066 ./models/423 nnet PCR,TEMP,AlkPhos_1,Cr_1,HRATE,DIARR,VOMIT 0.89625 0.11363146826
204/3066 ./models/423 scikit_lreg PCR,TEMP,AlkPhos_1,Cr_1,HRATE,DIARR,VOMIT 0.89625 0.11363146826
205/3066 ./models/468 scikit_lreg PCR,TEMP,AST_1,AlkPhos_1,Cr_1,TCo2_1,DIARR,WEAK 0.896242063492 0.13249130096
206/3066 ./models/81 nnet PCR,AST_1,Cr_1,DIARR 0.895964285714 0.144760004859
...
```

This information can be parsed by the ranking_scatter.py script to generate a scatter plot from it:

```bash
ranking_scatter.py  [-h] [-mode INDEX_MODE] [-rank RANKING_FILE]
                         [-pdf PDF_FILE] [-extra EXTRA_TESTS]
                         [-pred PRED_FILE] [-count COUNT_FILE] [-f1 F1_MIN]
                         [-op OPACITY] [-col COLUMNS] [-r RADIUS] [-x EXCLUDE]
```

* -mode, --index_mode: The indexing mode used to group data points, either PRED (predictor) or IMP (imputation). In the predictor mode, the models are grouped by the predictor algorithm, while in the imputation mode, the are grouped by the imputation algorithm, which needs to be indicated in the path of the model data.
* -rank, --ranking_file: The ranking file generated with rank_models.py
* -pdf, --pdf_file: The output pdf file with the resulting scatter plot.
* -extra, --extra_tests: Additional strings used as extra test to include a model in the scatter plot, these are searched in the model's path.
* -pred, --pred_file: A clean up version of the ranking is saved into this file in tsv format, only including the models with a mean F1-score higher than 0.9 and standard deviation greater than 0.05.
* -count, --count_file: This file contains the counts each input variable appears in all the ranked models with a mean F1-score higher than 0.9 and standard deviation greater than 0.05.
* -f1, --f1_min: Minimum F1-score of predictors to include
* -op, --opacity: Opacity of data points (between 0 and 255)
* -col, --columns: Number of label columns, 0 for no labels
* -r, --radius: Radius of data points, if 0 the radius is proportional to the number of variables in the model.
* -x, --exclude: List of predictors to exclude from plots

The ranking_scatter.py script also requires the files data/predictors.txt, data/imputation.txt, and data/alias.txt, where the meta information of the prediction algorithms, imputation methods, and variable aliases are stored.

The PRED mode should be used when we need a scatter plot where data points are grouped by prediction algorithm, an example of use would be:

```bash
python utils/ranking_scatter.py -mode PRED -rank out/ranking-pcr.txt -pdf out/ranking-pcr.pdf
```

where the ranking is stored in out/ranking-pcr.txt, and the resulting scatter plot is saved to out/ranking-pcr.pdf.

The IMP mode requires additional information in the ranking file indicating the imputation method and its parameters:

```text
...
30/486 .models/amelia/t65/df5/models/157 nnet PCR,TEMP,AlkPhos_1,TCo2_1,WEAK 0.89832967033 0.208233274224
31/486 .models/mice/t80/df10/models/157 lreg PCR,TEMP,AlkPhos_1,TCo2_1,WEAK 0.897609243697 0.146509692775
32/486 .models/hmisc/t50/df1/models/51 scikit_svm PCR,TEMP,AST_1,VOMIT 0.896658730159 0.146638114591
33/486 .models/mice/t50/df1/models/51 nnet PCR,TEMP,AST_1,VOMIT 0.895829365079 0.143090706794
34/486 .models/mice/t80/df10/models/157 nnet PCR,TEMP,AlkPhos_1,TCo2_1,WEAK 0.895710784314 0.101652999997
...
```

In the example above, the path to the models stores the imputation method (amelia, mice, hmisc) and different combination of parameters (t65, df5, df10, and so on). The points in the scatter plot will be grouped by imputation method, while one can use the parameter information to show only specific combinations. In the following example:

```bash
python utils/ranking_scatter.py -mode IMP -rank out/ranking-imputation-pcr.txt -pdf out/ranking-imputation-pcr.pdf -extra df10,t50 -r 30 -col 3
```

only the models generated with the df10,t50 parameters will be included in the resulting plot.

### Ranking ROC

The average [ROC curve](https://en.wikipedia.org/wiki/Receiver_operating_characteristic) for all the runs of a single model can be generated with the eval.py script, but to get a comparative plot of all the ROC curves for models with mean F1 score above 0.9, the ranking_roc.py script can be used. This script combines all the training iterations of each model listed in the ranking file, so the resulting ROC for a single model contains all predictions. Because the ROC for each model's run need to be evaluated, the training data inside needs to be available inside the models subfolder in the specified base folder:

```bash
ranking_roc.py [-h] [-mode INDEX_MODE] [-B BASE_DIR]
                    [-rank RANKING_FILE] [-pdf PDF_FILE]
                    [-extra EXTRA_TESTS] [-x EXCLUDE] [-f1 F1_MIN]
                    [-op OPACITY] [-w WEIGHT] [-col COLUMNS]
```

* -mode, --index_mode: The indexing mode used to group data points, either PRED (predictor) or IMP (imputation). In the predictor mode, the models are grouped by the predictor algorithm, while in the imputation mode, the are grouped by the imputation algorithm, which needs to be indicated in the path of the model data.
* -B, --base_dir: Base folder containing the models subfolder with the training and testing data of all models to include to generate ROC plots for.
* -rank, --ranking_file: The ranking file generated with rank_models.py
* -pdf, --pdf_file: The output pdf file with the resulting ROC plots.
* -extra, --extra_tests: Additional strings used as extra test to include a model in the ROC plot, these are searched in the model's path.
* -x, --exclude: List of predictors to exclude from plots
* -f1, --f1_min: Minimum F1-score of predictors to include
* -op, --opacity: Opacity of data points
* -w, --weight: Line weight
* -col, --columns: Number of label columns, 0 for no labels

An example of use would be:

```bash
python utils/ranking_roc.py -mode PRED -rank out/ranking-pcr.txt -pdf out/roc-over90-pcr.pdf
```

where the models subfolder inside the predictor's root folder is used as default.

### Aggregated ROC curve

The aggregated_roc.py generates ROC curves that aggregate all models and all training/testing iterations within each model for each prediction algorithm. This script does not require a ranking file, it simply uses the available model information.

```bash
aggregated_roc.py [-h] [-B BASE_DIR] [-pdf PDF_FILE] [-x EXCLUDE]
                       [-op OPACITY] [-col COLUMNS] [-i INTERVAL]
```

* -B, --base_dir: Base folder containing the models subfolder with the training and testing data of all models to include to generate ROC plots for.
* -pdf, --pdf_file: The output pdf file with the resulting ROC plots.
* -x, --exclude: List of predictors to exclude from plots
* -op, --opacity: Opacity of data points (between 0 and 255)
* -col, --columns: Number of label columns, 0 for no labels
* -w, --weight: Line weight
* -i, --interval: Picks one model for the aggregated ROC curve for every interval models.

This script can take long time to run if there are many models, so the interval parameter can be set to use only a fraction of all models:

```bash
python utils/aggregated_roc.py -pdf out/aggregated-roc-nopcr.pdf -w 2 -i 10
```