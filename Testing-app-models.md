Once the models are exported as indicate [here](https://github.com/broadinstitute/ebola-predictor/wiki/Exporting-Android-app#package-models), we can use the the test.py script to generate the predictions that the app would generate on all the cases available in the original data file, simply by running:

```bash
test.py
```

The output includes the total number of cases evaluated, and the number of matches and misses.