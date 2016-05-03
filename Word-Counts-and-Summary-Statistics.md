A very important part of NLP is word counting. Word count distributions give the most basic intuition for a data set and can be very useful as a form of summary statistic.

Relevant Scripts:
```word_tokenize.py```
```wordCount.py```

Requirements:
NLTK is required for this task. NLTK contains both the sentence and word tokenizers that are used before the words are counted. Installation instructions can be found here: http://www.nltk.org/install.html

Description of scripts:
```word_tokenize.py``` creates new files where each line corresponds to a single sentence with tab-separated words. These are already included in the repo, but if you want to change anything in the tokenization process this is the file to change.

```wordCount.py``` merely loads the tokenized sentences created by ```word_tokenize.py``` and counts the words.