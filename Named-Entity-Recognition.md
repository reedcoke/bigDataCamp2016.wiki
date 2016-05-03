When analyzing a data set of natural communication, it's often important to be able to identify real-world entities that are mentioned. Entities can include people, organizations, times, or a number of other categories.

***Requirements:***

This task relies on [NLTK](http://www.nltk.org/install.html) as well as the [Stanford NER](http://nlp.stanford.edu/software/CRF-NER.shtml#Download) system.

***Relevant Scripts:***

```ner.py``` makes calls to the Stanford NER in order to count the number of times that each PERSON entity appears in each book of LOTR. Note that ```ner.py``` uses the ```tag_sents``` function, which is able to tag an entire book at once, rather than each sentence one at a time. This drastically reduces runtime.