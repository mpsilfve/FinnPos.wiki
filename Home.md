### General

Welcome to the FinnPos wiki!

FinnPos is an open-source statistical morphological tagging and lemmatization toolkit for Finnish and other morphologically rich languages. It is based on the CRF framework.

The FinnPos toolkit includes a high accuracy tagger for Finnish, `ftb-label`. It is trained on
the [FinnTreeBank 1 corpus](http://www.ling.helsinki.fi/kieliteknologia/tutkimus/treebank/index.shtml)
 and uses the Finnish open-source morphological analyzer [OMorFi](https://code.google.com/p/omorfi/). For information on building and using `ftb-label`, see [FinnTreeBank tagger](https://github.com/mpsilfve/FinnPos/wiki/FinnTreeBank-tagger).

For advice on installation and system requirements, see [Build and Install](https://github.com/mpsilfve/FinnPos/wiki/Build-and-Install).

### Utilities

FinnPos includes the following utilities:

[`finnpos-train`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–train) -- A utility for training your own models (see [Training your own models](https://github.com/mpsilfve/FinnPos/wiki/Training-your-own-models)).

[`finnpos-label`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–label) -- A utility for morphological tagging of text using an existing model (see [Tagging and lemmatization](https://github.com/mpsilfve/FinnPos/wiki/Tagging-and-Lemmatization)).

[`finnpos-eval`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–eval) -- A utility for comparing a gold standard and tagged corpus (see [Tagging and lemmatization](https://github.com/mpsilfve/FinnPos/wiki/Tagging-and-Lemmatization)).

[`finnpos-ratna-feats.py`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–ratna–feats.py) -- A feature extraction script which extracts a pre-defined set of features (see [Feature extraction](https://github.com/mpsilfve/FinnPos/wiki/Feature-extraction)).

[`ftb-label`](https://github.com/mpsilfve/FinnPos/wiki/FinnTreeBank-tagger) -- A tagger and lemmatizer for Finnish.