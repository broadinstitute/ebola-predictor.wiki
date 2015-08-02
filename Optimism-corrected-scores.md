```bash
optimistic_scores.py [-mode INDEX_MODE] [-B BASE_DIR]
                     [-rank RANKING_FILE] [-out OUTPUT_FILE]
                     [-s SCORES] [-extra EXTRA_TESTS] [-x EXCLUDE]
                     [-i ITERATIONS]
```

  -h, --help            show this help message and exit
  -mode INDEX_MODE, --index_mode INDEX_MODE
                        Indexing mode, either PRED or IMP
  -B BASE_DIR, --base_dir BASE_DIR
                        Base folder
  -rank RANKING_FILE, --ranking_file RANKING_FILE
                        Ranking file
  -out OUTPUT_FILE, --output_file OUTPUT_FILE
                        Output file
  -s SCORES, --scores SCORES
                        Scores to compute
  -extra EXTRA_TESTS, --extra_tests EXTRA_TESTS
                        Extra tests to include a prediction in the plot, comma
                        separated
  -x EXCLUDE, --exclude EXCLUDE
                        Predictors to exclude from analysis
  -i ITERATIONS, --iterations ITERATIONS
                        Number of bootstrap iterations

```bash
python utils/optimistic_scores.py -mode PRED -rank out/ranking-pcr.txt -out out/predictors-optimistic-scores-pcr.tsv -s precision,recall,f1,brauer,auc -i 5
```