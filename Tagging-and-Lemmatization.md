### Tagging without a morphological analyzer

You can start out with a tokenized file where each line contains one word form and sentences are separated by newlines. For example

<pre>
A
dog
barks
.

A
cat
meows
.
</pre>

Pipe the input through the same feature extraction script you used to process the training and development data (for example `finnpos-ratna-feats.py`). You can then pipe the output to `finnpos-label`.

<pre>$ cat tokenized_input | finnpos-ratna-feats.py freqent_word | finnpos-label model_file > tagged_input</pre>

The tagged text will be in [FinnPos data format](https://github.com/mpsilfve/FinnPos/wiki/Data-formats) 

### Tagging with a morphological analyzer

The script `ftb-label` uses a morphological analyzer. You can modify it to utilize a custom analyzer instead. The script is located in `FinnPos/bin/`.
