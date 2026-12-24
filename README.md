<<<<<<< HEAD

pyt# Spam Filter: Build It, Then Break It

AWS AI/ML Week 3 project. A TF-IDF + Naive Bayes spam detector, tested with tricky messages and then improved.

**Dataset:** [SMS Spam Collection (UCI)](https://archive.ics.uci.edu/dataset/228/sms+spam+collection), 5,574 messages (747 spam). The notebook downloads it from a [public GitHub copy](https://github.com/justmarkham/pycon-2016-tutorial/blob/master/data/sms.tsv), so it is not uploaded here.

## Run it
```
pip install -r requirements.txt
jupyter notebook spam_filter.ipynb
```
It also runs in Google Colab (internet needed to download the data).

## Baseline results (80/20 split)
| | Accuracy | Precision | Recall |
|---|---|---|---|
| Train | 97.3% | 100% | 79.7% |
| Test | 96.0% | 100% | 72.0% |

Always answering "not spam" would already score 85.6%, so recall matters: the model misses over a quarter of the spam.

## Breaking the filter
| My message | Model said | Should be | Why it failed |
|---|---|---|---|
| Cl@im your fr33 g1ft card now | not spam | spam | Spelling tricks split or hide the key words |
| W1NNER!! Y0u h4ve w0n a pr1ze, c4ll n0w | not spam | spam | The model knows none of these word pieces |
| F.R.E.E m.o.n.e.y waiting for you, r3ply Y3S | not spam | spam | Dots break words into single letters, which are ignored |
| Hello, your parcel is waiting. Kindly confirm your delivery details at our website today. | not spam | spam | Polite tone, few typical spam words |
| Dear customer, we noticed unusual activity on your account. Please verify your password using the link we sent. | not spam | spam | Businesslike phishing looks like normal mail to it |
| Congrats! You won our class prize. Text WIN to claim your free cash award | spam | not spam | Judged by words such as "won", "claim" and "free", not by context |

"Not free, just confirming lunch at 1pm" was classified correctly (not spam), so that negation trick did not work.

The "why" column is my interpretation, based on which words the model recognised.

## Improvement (70/15/15 split)
| Model (validation) | Accuracy | Precision | Recall |
|---|---|---|---|
| Words + Naive Bayes | 95.8% | 100% | 68.8% |
| Words + Logistic Regression | 97.5% | 88.9% | 92.9% |
| Characters + Logistic Regression | 99.5% | 100% | 96.4% |

The character model scored **99.3% accuracy, 99.1% precision and 95.5% recall** on the test set. On my tricks it fixed only one (the fake security notice).

## Limits
- The data has 403 duplicate rows, so some test messages may also appear in training. Scores may be a little optimistic.
- The messages are old, mostly English SMS, not modern email.

## What I learned
A high test score does not mean a filter is hard to fool. Counting words or characters finds patterns but does not understand meaning.
=======
# Week---3
>>>>>>> b8a4674da67ee1fa231561e068af4a0eb0a78b3a
