The utilities `finnpos-train` and `finnpos-label` read and write input sentences in a five column tabulator separated format where the columns denote

1. Word form (e.g. "dogs").
1. Features separated by spaces (e.g. "WORD=dogs PREV_WORD=the").
1. lemma (e.g. "dog").
1. Label (e.g. "NN").
1. Annotations (arbitrary text without tabulators).

E.g. 

`dog\ \ \ \ \ \ \ \ WORD=dogs PREV_WORD=the        dog        NN        _`

