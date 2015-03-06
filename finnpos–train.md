### Usage

`finnpos-train config_file train_file dev_file model_output_file`

### Description 

Train your own morphological taggers and lemmatizers.

`config_file` - Used to control the properties of the tagger. Its format is specified below.

`train_file` - Used to extract features and estimate parameters.

`dev_file` - Used for early stopping of the training procedure. 

The training file and development file need to conform the the [FinnPos data format](https://github.com/mpsilfve/FinnPos/wiki/Data-formats).

### Config file format

Every line in the config file has to contain a valid attribute name and its value separated by "=", e.g.

`max_train_passes=50` 

Additionally config files may contain empty lines and comment lines prefixed with "#".
 
Valid attributes and their possible values:

* `estimator`. The estimator used to train the CRF model. Currently, only the value `AVG_PERC` (averaged perceptron) is supported. Default `AVG_PERC`.
* `inference`. The inference criterion. Currently, only the value `MAP` (maximum a postriori assignment) is supported. Default `ML`.
* `suffix_length`. The maximal suffix length used in feature extraction during lemmatization. Its values should be a positive integer. Default `10`.
* `degree`. The degree of structured features used by the tagger. Currently, the only value supported is 2. Default `2`.
* `max_train_passes`. The maximal number of training passes during estimation of tagger parameters. The values should be a non-negative integer. Default `50`.
* `max_lemmatizer_passes`. The maximal number of training passes during estimation of lemmatizer parameters. The values should be a non-negative integer. Default `50`.
* `max_useless_passes`. Determined the maximal number of passes over the training data that do not improve the tagging accuracy for the development data. Used in early stopping of tagger and lemmatizer estimation. Default `3`.
* `guess_mass`. A generative label guesser is used to prune the label candidates considered for each word during training. `guess_mass` is a float in range (0, 1.0) which detemines the mass preserved by the guesser for each word. Default `0.99`.  
* `beam_mass`. FinnPos uses an adaptive beam to prune search histories during beam search. This parameter determines the probability mass of the beam. Value in the range (0, 1.0). Default `0.99`.
* `regularization`. Unimplemented.
* `delta`. Unimplemented.
* `sigma`. Unimplemented.

### Example

The configuration file `FinnPos/data/ftb/omorfi_config`

<code><pre>
\# Config file for FinnTreeBank tagger.
guess_mass=0.999
beam_mass=0.999
max_train_passes=3
max_lemmatizer_passes=7</pre></code>

Training the model `ftb.omorfi.model`

<code><pre>
</code></pre>