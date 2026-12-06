# Project-3
Exploring Keyword Co-occurrence Networks in Scientific Publications

This project analyzes how keywords co-occur across 49 academic articles. The analysis builds a weighted network from these co-occurrences and examines which keywords are the most connected and which pairs appear together most often.

## Repository contents

- `data/keywords_data.csv`: the keyword dataset, with one article per row and up to 12 keyword columns per article.
- `Project 3.ipynb`: the full analysis, covering loading and cleaning the data, building the co-occurrence matrix, constructing the network, computing degree and strength, ranking keywords and pairs, and plotting degree against strength.
- `Project 3 Report.pdf`: a written report of the results.

## How to run

1. Clone the repository and open `Project 3.ipynb` in Jupyter or VS Code.
2. Run the cells from top to bottom. The notebook loads the data with the relative path `data/keywords_data.csv`, so run it from the repository folder.

## Requirements

- Python 3
- pandas
- networkx
- matplotlib
- nltk (used for `FreqDist`)

Install them with:

```
pip install pandas networkx matplotlib nltk
```
