### Training a tagger

You can start with development and training data in a format where each line contains a word form, lemma and label separated by tabs and consequtive sentences are separated by newlines. E.g.
<pre>
The    the    DT
dog    dog    NN
barks  bark   VBZ
.      .      .

The    the    DT
cat    cat    NN
meows  meow   VBZ
.      .      .
</pre>

In addition to the training and development data files, you need a list of frequent word forms in the training data. The defition of "frequent" could be e.g. all word forms occurring at least 10 times. The default feature extraction script [`finnpos-ratna-feats.py`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–ratna–feats.py) only extracts orthographic features such as word suffixes and capitalization information for rare words.

Once you have your list of frequent word forms, the training and development data can be piped through `finnpos-ratna-feats.py` to extract features. Of course, you may also use a custom made feature extraction script (see [`finnpos-ratna-feats.py`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–ratna–feats.py) for details).

<pre>$ cat training_data | finnpos-ratna-feats.py frequent_word_list > training_feats</pre>

Once you write a configuration file, you can now use [`finnpos-train`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–train) to train a model.

<pre>$ finnpos-train config_file training_feats development_feats your_tagger_file</pre>

### Adding custom features

Sometimes it may be a good idea to supplement `finnpos-ratna-feats.py` with additional features. For example when using a morphological analyzer, you might want to add morphological analyses as features. 

You can add custom features before `finnpos-ratna-feats.py`. Your training file needs to conform to the [FinnPos five column data format](https://github.com/mpsilfve/FinnPos/wiki/Data-format). For example

<pre>
The    _              the    DT      _
dog    IS_ANIMAL      dog    NN      _
barks  ANIMAL_SOUND   bark   VBZ     _
.      _              .      .       _

The    _              the    DT      _
cat    IS_ANIMAL      cat    NN      _
meows  ANIMAL_SOUND   meow   VBZ     _
.      _              .      .       _
</pre>