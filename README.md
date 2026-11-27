# MSCS 634 Lab 6 – Association Rule Mining

**Shawn Miller** | Advanced Big Data and Data Mining (MSCS-634-B01)

## Purpose
This lab uses Apriori, FP-Growth, and Seaborn to identify and visualize products commonly purchased together.

## Key findings
- The cleaned sample contained 250 baskets and 129 products. Whole milk appeared in 66 baskets (26.4%).
- Both methods found 124 itemsets and 25 matching rules using 2% support and 40% confidence.
- Cereals → whole milk had 100% confidence and 3.79 lift, but only five baskets supported it.
- Sausage → rolls/buns had 5.6% support, 53.8% confidence, and 2.36 lift, making it a possible promotion candidate.
- FP-Growth was slightly faster (2.94 ms versus 3.44 ms, median of five mining runs using standalone implementations).

## Challenges and decisions
I standardized product names, used identical thresholds, and verified support values against the baskets. The full dataset and `mlxtend` were unavailable during testing, so I used the included 250-basket extract and standalone implementations. Because the sample is not random, the rules need further validation.

## Run the notebook
```bash
python -m pip install -r requirements.txt
jupyter notebook MSCS_634_Lab_6.ipynb
```
Keep the CSV in the notebook folder and select **Run All**. Saved outputs are included. Install `mlxtend` to use the library implementations; timings may change. The full CSV can also be downloaded from the source below and selected in the first code cell. The written findings describe the included sample.

## Sources
- [Groceries dataset](https://search.r-project.org/CRAN/refmans/arules/html/Groceries.html)
- [Public CSV source](https://raw.githubusercontent.com/MartinThoma/algorithms/master/arules/groceries.csv)
- Course Chapters 4 and 5; Code Examples 9, *Frequent Patterns*.
