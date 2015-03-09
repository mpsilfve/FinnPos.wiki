FinnTreeBank tagger is a high accuracy morphological tagger and lemmatizer for Finnish. It is trained on FinnTreeBank 1 and uses the open-source Finnish morphological analyzer OMorFi.

See [Build and install](https://github.com/mpsilfve/FinnPos/wiki/build-and-install) for instruction on installation.

The input format is one word pre line where sentences are separated by newlines. For example

<pre>
Koira
haukkuu
.

Kissa
naukuu
.
</pre>

You can label sentences thus:

<pre>cat input | ftb-label > output</pre>

