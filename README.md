# project2-p53-analysis
Does ZMAT3 respond to p53 loss in lung squamous cell carcinoma?
# Does *ZMAT3* respond to p53 loss in lung squamous cell carcinoma?

## The question

p53 is a tumour suppressor protein that switches on genes which slow or stop cell growth. In many cancers it is broken by a mutation in the *TP53* gene.

*ZMAT3* is a known p53 target, so if its expression depends on p53, it should be lower in tumours where *TP53* is mutated. This project asks:

1. Is *ZMAT3* expressed in lung squamous tumours?
2. Is its expression different between tumours and normal lung tissue?
3. Is its expression different between *TP53*-mutant and *TP53* wild-type tumours?

## Gene and cancer type

- **Gene:** *ZMAT3*
- **Cancer type:** Lung squamous cell carcinoma (LUSC)

## How to run the notebooks

The notebooks run in Google Colab.

1. Go to [Google Colab](https://colab.research.google.com) and choose **File → Open notebook → GitHub**.
2. Paste in the URL of this repository and select a notebook.
3. Choose **Runtime → Restart session and run all**. The setup cells at the top load the data, so they need to run before anything else.

There are two notebooks, and each one runs on its own:

- **Notebook 01 — Clean the cohort, describe the patients** cleans the LUSC clinical data and summarises the patient cohort (Table 1).
- **Notebook 02 — Does your gene respond to p53 loss?** runs the *ZMAT3* analysis: expression across cancer types, both statistical comparisons and the figure.

## Answer

*ZMAT3* is modestly but significantly higher in *TP53*-mutant than in wild-type lung squamous tumours (+0.27 log2 TPM, about 1.2-fold; Mann–Whitney p = 0.015), which is the opposite of what we'd expect for a p53-induced gene and suggests that something else, such as 3q26 amplification or p63, may be driving its expression.
