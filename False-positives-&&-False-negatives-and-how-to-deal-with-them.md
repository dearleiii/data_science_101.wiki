[Making errors your friend.](https://towardsdatascience.com/false-positive-and-false-negative-b29df2c60aca)

False positives and false negatives, technically referred to as type I error and type II error respectively.

However data scientists can choose and tweak the algorithm(s) or dials for either more false positives or false negatives and **strike a balance that meets the spend** of each use case.

**Precision = True Positives/(True Positives + False Positives)**

**Recall = True Positives/(True Positives + False Negatives)**

![Precision & Recall](https://cdn-images-1.medium.com/max/1600/1*LNGVSeNcVeCx6pekk0-kNA.png)

**F-Measure = 2* (Precision*Recall)/(Precision + Recall)**

### Null Hypothesis H0 (and the Alternative Hypothesis H1 / HA)

The null hypothesis is the one to be tested and the alternative is everything else.

The concept of the null hypothesis is similar to: innocent until proven guilty. Therefore, the null hypothesis is the present state of affairs, while the alternative is our personal opinion.

In data-driven decision-making, it consists of the following steps:

![Hypothesis steps](https://raw.githubusercontent.com/dearleiii/data_science_101/master/wiki_imgs/hypothesisdecisions.png)


Concepts in testing: 

* Two-Sided Test

* One-Sided Test




### Which error would you say is more serious?

### Q & A

* “Can you provide examples of situations when a false positive has a better outcome than a false negative?” (and vice versa)
[examples](https://www.quora.com/In-Data-Science-is-it-preferable-to-have-too-many-false-negatives-or-too-many-false-positives)

**Statement:** The patient has cancer.

False positive: Predicting that a patient has cancer when he does not.

False negative: Predicting that a patient does not have cancer when in fact he does.

In this case, False positives are okay. The patient might get an initial shock. However, doctors will later find out that he doesn’t have cancer. This is better than not detecting the cancer in the first place.

Let’s take another use-case of spam-filtering. Your mail service provides like gmail/outlook automatically does this.

**Statement:** This email is SPAM.

False Positive: Predicting that an email is spam when it’s not.

False Negative: Predicting that an email is not spam (or harmless) when it is.

In this case, False negatives are okay. 