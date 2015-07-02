When many models are generated using the batch mode or the job submission system, where each model corresponds to a different selection of algorithm parameters or a different selection of input variables, it is useful to generate plots that give an idea of how these models compare with each other in terms of various performance measures. The pipeline provides an number of scripts to generate these kind of plots.

### Ranking models

The ranking_scatter script is useful to generate a scatter plot representation of a large ensemble of models generated using the batch mode, either locally or through LSF jobs.

```bash
python utils/ranking_scatter.py -rank out/ranking-pcr.txt -pdf out/ranking-pcr.pdf
```

### Ranking ROC

How to use ranking_roc.py

### Aggregated ROC curve

How to use aggregated_roc.py

Need to remove report_scatter.py