### General

FinnPos extracts so called unstructured features such as word forms, word suffixes and other orthographic features from the input sentence and uses those to label the input. Additionally, it uses structured features, which model chains of morphological labels.

Users are free to define their own unstructured features or use a pre-defined feature set. The predefined features are extracted using a Python 3 script [`finnpos-ratna-feat.py`](https://github.com/mpsilfve/FinnPos/wiki/finnpos–ratna–feats.py). You can pipe text through the utility and it will write the output in the FinnPos [five column data format](https://github.com/mpsilfve/FinnPos/wiki/Data-formats).

If you want to define a custom feature extraction script, it may be a good to make your own copy of `finnpos-ratna-feats.py` and modify it. The script is located in `FinnPos/bin/`.

The output of all feature extractors should conform to [the FinnPos data format](https://github.com/mpsilfve/FinnPos/wiki/Data-formats). 

Training data and development data needs to contain unique lemmas and morphological labels for each word. Example

<code><pre>$ cat input
The
dog
barks
.

The
cat
meows
</pre></code><code><pre>$ cat input | ./mini-feats.py frequent_word_list 
./mini-feats.py: Reading from STDIN. Writing to STDOUT.
The	WORD=The LC_WORD=the	_	_	_
dog	WORD=dog LC_WORD=dog	_	_	_
barks	WORD=barks LC_WORD=barks	_	_	_
.	WORD=. LC_WORD=.	_	_	_

The	WORD=The LC_WORD=the	_	_	_
cat	WORD=cat LC_WORD=cat	_	_	_
meows	WORD=meows LC_WORD=meows	_	_	_
.	WORD=. LC_WORD=.	_	_	_
</pre></code>