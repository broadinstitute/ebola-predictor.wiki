[Bootstrap methods](https://en.wikipedia.org/wiki/Bootstrapping_(statistics)) allow to estimate the optimistic bias (the difference between the performance of the predictors on the training data and new samples). The pipeline provides a script to estimate this bias on 5 different performance scores (precision, recall, F1, Brier, AUC), using the method described by [Harrell et al](http://www.unt.edu/rss/class/Jon/MiscDocs/Harrell_1996.pdf).

```bash
optimistic_scores.py [-mode INDEX_MODE] [-B BASE_DIR]
                     [-rank RANKING_FILE] [-out OUTPUT_FILE]
                     [-s SCORES] [-extra EXTRA_TESTS] [-x EXCLUDE]
                     [-i ITERATIONS]
```

* -mode, --index_mode: Indexing mode, either PRED or IMP
* -B, --base_dir: Base folder
* -rank, --ranking_file: Ranking file with scores obtained from cross-validation calculation
* -out, --output_file: Output file to save the original scores, mean and standard deviation of the scores, and optimistic-corrected scores
* -s, --scores: Scores to compute (precision, recall, f1, brier, auc), must be comma-separated without spaces
* -f1, --f1_min: Minimum F1-score of predictors to include (0.9 by default)
* -extra, --extra_tests: Extra tests to include a prediction in the plot, comma separated
* -x, --exclude: Predictors to exclude from analysis
* -i , --iterations: Number of bootstrap iterations

An example of use is the following:

```bash
python utils/optimistic_scores.py -mode PRED -rank out/ranking-pcr.txt -out out/predictors-optimistic-scores-pcr.tsv -s precision,recall,f1,brier,auc -i 100
```

where estimation of the bias is computed for all five performance metrics, using 100 bootstrapped sampled, for all models in the ranking file with an average F1-score of 0.9 or higher. The resulting tsv file has the following format:

```text
Predictor	Variables	precision	recall	f1	brier	auc
LR	Temperature, AST, ALK, Heart rate, Diarrhea	0.867,0.007,0.026,0.860	0.963,0.001,0.016,0.962	0.913,0.004,0.016,0.908	0.898,0.005,0.011,0.893	0.933,0.006,0.017,0.927	0.933,0.006,0.017,0.927
LR	Temperature, AST, Heart rate, Diarrhea	0.906,0.003,0.021,0.904	0.951,-0.001,0.016,0.952	0.928,0.001,0.014,0.927	0.909,0.002,0.009,0.907	0.947,0.003,0.015,0.943	0.947,0.003,0.015,0.943
ANN	Temperature, AST, Heart rate, Diarrhea	0.906,0.003,0.018,0.903	0.945,0.004,0.019,0.940	0.925,0.004,0.014,0.921	0.911,0.003,0.009,0.909	0.947,0.002,0.016,0.945	0.947,0.002,0.016,0.945
```

where the column for each score contains 4 values separated by comma: the score on the original sample, the mean and standard deviation of the optimistic bias computed over all the bootstrapped samples, and the corrected score (the original score minus the bias).

