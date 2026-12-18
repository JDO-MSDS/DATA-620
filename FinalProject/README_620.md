# What Makes a Message Win? Text and Network Analysis of Headline A/B Tests

**Joao De Oliveira** · DATA 620 Final Project

## Question
Upworthy, a progressive news site, ran a randomized A/B test for almost every story it published, showing visitors different headlines for the same story and counting clicks. Using those experiments, this project asks:
- **H1 (wording):** Within the same test, which wording features (questions, numbers, "you", emotional words, curiosity-gap phrasing) raise click rates?
- **H2 (prediction):** Can a model that only sees the text of two headlines pick the winner in tests it has never seen, better than a 50% coin flip?

It also builds a network of words that appear together in headlines, finds themes with Louvain community detection, and checks which themes win more often.

## Data
The Upworthy Research Archive, exploratory dataset (Matias, Munger, Aubin Le Quere & Ebersole, 2021, *Nature Scientific Data*), CC BY 4.0, from [osf.io/jd64p](https://osf.io/jd64p/). A copy is in `dataset/`.
- **Raw:** 22,666 packages (a headline plus an image) from 4,873 tests, created between January 2013 and April 2015.
- **After cleaning:** 8,923 packages in 2,056 comparison groups (same test and same image) from 1,997 tests, with 32.6 million impressions. The median click rate is 0.93%.

## Methods
- **Cleaning:** drop the 1,050 tests from the period with likely randomization problems (June 25, 2013 to January 10, 2014), merge identical packages, and compare headlines only within the same test and image.
- **Text features:** length, questions, numbers, "you", first person, exclamation marks, quotations, curiosity-gap words, and VADER sentiment.
- **H1:** fixed-effects regression of click log-odds, weighted by impressions, with standard errors clustered by test.
- **Word network:** co-occurrence network weighted by pointwise mutual information (PMI), Louvain communities, and theme win rates with a bootstrap by test.
- **H2:** pairwise winner prediction (logistic regression, gradient boosting, TF-IDF). The model is chosen with 5-fold cross-validation grouped by test on 2013–2014 tests, then tested once on 2015 tests.

## Key findings
**H1: wording matters.** These are changes in the odds of a click, holding the story and image fixed:

| Feature | Effect | 95% CI |
| --- | --- | --- |
| Contains a number | +6.6% | +3.2% to +10.1% |
| Curiosity-gap words | +3.9% | +1.7% to +6.2% |
| Negative words (+0.1 share) | +2.3% | +1.3% to +3.3% |
| One more word | +1.2% | +0.8% to +1.6% |
| Positive words (+0.1 share) | −1.1% | −2.0% to −0.2% |
| Question mark | −10.1% | −12.7% to −7.5% |
| Exclamation mark | −12.6% | −18.3% to −6.6% |

"You", first person and quotations made no detectable difference.

**Word network.** 255 words and 1,374 links form 12 themes (modularity 0.445). Six themes won 53.0–54.7% of the pairs where only one headline used them, led by "years / lot / young" (54.7%), "really / guy / minimum" (54.3%) and "best / heard / new" (54.2%). Subject themes such as gender ("women / woman / men") or LGBT and family ("kids / talk / gay") were close to 50%. How a headline frames a story mattered more than what it was about.

**H2: the text model beats a coin flip on future tests.**

| Evaluation | Accuracy | ROC AUC |
| --- | --- | --- |
| 5-fold grouped CV, 2013–2014 tests (best model: TF-IDF + handcrafted features, logistic regression, C = 0.25) | 58.8% | 0.622 |
| Held-out 2015 tests, all 2,640 pairs | 58.8% | 0.631 |
| Held-out 2015 tests, 583 pairs with a clear winner | 67.4% | 0.757 |
| Coin-flip baseline | 50.0% | 0.500 |

The handcrafted features alone reached 54.4% in cross-validation, so most of the signal is in specific words and phrases.

**Limitation:** clicks measure attention, not persuasion. A headline that gets more clicks is not necessarily one that changes minds.

## Files
- `notebook/final_project_message_testing.ipynb`: code, outputs and analysis
- `dataset/upworthy-archive-exploratory-packages-03.12.2020.csv`: the exploratory dataset (CC BY 4.0)
- `README.md`: this file

## How to run
Open the notebook in Google Colab or Jupyter and run all cells. It loads the data from this repository through `DATA_URL` (or from a local copy of the CSV next to the notebook) and runs in about a minute. It needs `pandas`, `numpy`, `matplotlib`, `networkx`, `statsmodels`, `scikit-learn`, `scipy` and `vaderSentiment` (installed by the first cell). The outputs were produced in Google Colab. Other library versions can change the cross-validation scores slightly.
