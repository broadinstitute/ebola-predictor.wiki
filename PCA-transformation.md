We can perform [Principal Component Analysis](https://en.wikipedia.org/wiki/Principal_component_analysis) (PCA) on the entire dataset to extract a number of principal components, and transform the training/testing sets according to the PCA transformation. This functionality is still experimental, but can be used through the pca.py script:

```bash
pca.py [-h] [-B BASE_DIR] [-N NAME]
```

* -B, --base_dir: Base directory storing the models
* -N, --name: Model name

For example, if we have all the training/test files for a model stored in ./models/combined then we would run:

```bash
pca.py -N combined
```

Each training/testing set is transformed (and overwritten) so the predictors can be trained using the principal components as inputs.