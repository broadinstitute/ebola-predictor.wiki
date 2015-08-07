Using the batch mode one can generate several parametrizations of the same model, and in situations where the testing set for each parametetrization is small, it could be useful to aggregate all the predictions in a single vector to compare it with the corresponding observed values. This larger testing set can then be used to evaluate different classification measures. The aggregated_scores.py script allows to do this: 

```bash
aggregated_scores.py [-h] [-mode INDEX_MODE] [-B BASE_DIR]
                          [-rank RANKING_FILE] [-out OUTPUT_FILE]
                          [-s SCORES] [-f1 F1_MIN] [-extra EXTRA_TESTS] 
                          [-x EXCLUDE] [-c CONFIDENCE] [-i ITERATIONS] [-b]      
```

* -mode, --index_mode: Indexing mode, either PRED or IMP
* -B, --base_dir: Base folder
* -rank, --ranking_file: Ranking file
* -out, --output_file: Output file
* -f1, --f1_min: Minimum F1-score of predictors to include (0.9 by default)
* -s, --scores: List of scores to compute, comma separated and from: precision, recall, f1, brier, auc
* -extra, --extra_tests: Extra tests to include a prediction in the plot, comma separated
* -x, --exclude: Predictors to exclude from analysis
* -c, --confidence: Confidence to use in the bootstrap intervals
* -i, --iterations: Number of bootstrap iterations
* -b, --bootstrap: Use bootstrap to generate confidence intervals

An example of use would be:

```bash
python utils/aggregated_scores.py -mode PRED -rank out/ranking-pcr.txt -out out/predictors-over90-scores-pcr.tsv -s f1,auc
```

The supported scores are the following:

* [Precision](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html)
* [Recall](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.recall_score.html)
* [F1-score](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html)
* [Brier score](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.brier_score_loss.html)
* [AUC score](http://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html)

[Bootstrapping](http://stackoverflow.com/a/19132400) can be used to determine confidence intervals of the different scores, by setting the confidence value and the number of bootstrap iterations.
