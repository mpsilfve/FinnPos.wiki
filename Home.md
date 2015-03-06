### General

Welcome to the FinnPos wiki!

FinnPos is an open-source statistical morphological tagging and lemmatization toolkit for Finnish and other morphologically rich languages. It is based on the CRF framework.

FinnPos can be used both with and without a morphological analyzer. The FinnPos source includes training data for `ftb-label` which is a morphological tagger and lemmatizer for Finnish utilizing the Finnish open-source morphological analyzer [OMorFi](https://code.google.com/p/omorfi/). `ftb-label` is trained using the [FinnTreeBank 1 corpus](http://www.ling.helsinki.fi/kieliteknologia/tutkimus/treebank/index.shtml). For information on building and using `ftb-label`, see [FinnTreeBank tagger](https://github.com/mpsilfve/FinnPos/wiki/FinnTreeBank-tagger).

For advice on installation and system requirements, see [Build and Install](https://github.com/mpsilfve/FinnPos/wiki/Build-and-Install).

### Utilities

FinnPos includes the following utilities:

[`finnpos-train`](https://github.com/mpsilfve/FinnPos/wiki/Home/finnpos-train) -- A utility for training your own models (see [Training your own models](https://github.com/mpsilfve/FinnPos/wiki/Training-your-own-models)).

[`finnpos-label`](https://github.com/mpsilfve/FinnPos/wiki/Home/finnpos-label) -- A utility for morphological tagging of text using an existing model (see [Tagging and lemmatization](https://github.com/mpsilfve/FinnPos/wiki/Tagging-and-Lemmatization)).

[`finnpos-eval`](https://github.com/mpsilfve/FinnPos/wiki/Home/finnpos-eval) -- A utility for comparing a gold standard and tagged corpus (see [Tagging and lemmatization](https://github.com/mpsilfve/FinnPos/wiki/Tagging-and-Lemmatization)).

[`finnpos-ratna-feats.py`](https://github.com/mpsilfve/FinnPos/wiki/Home/finnpos-ratna-feats.py) -- A feature extraction script which extracts a pre-defined set of features (see [Feature extraction](https://github.com/mpsilfve/FinnPos/wiki/Feature-extraction)).
