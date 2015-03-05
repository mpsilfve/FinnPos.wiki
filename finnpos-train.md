### Purpose 

Train your own morphological taggers and lemmatizers.

### Usage

`finnpos-train config_file train_file dev_file model_output_file`

### Config file format

Every line in the config file has to contain a valid attribute name and its value separated by `=`, e.g.

`max_train_passes=50` 

Additionally config files may contain empty lines and comment lines prefixed with `#`.
 
Example:

<code><pre>
foo
bar
baz
<pre></code>
