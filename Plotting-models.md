### Ranking models

The ranking_scatter script is useful to generate a scatter plot representation of a large ensemble of models generated using the batch mode, either locally or through LSF jobs.

```bash
python utils/ranking_scatter.py -rank out/ranking-pcr.txt -pdf out/ranking-pcr.pdf
```