The utilities `finnpos-train` and `finnpos-label` read and write input sentences in a five column tabulator separated format where each row corresponds to one word and the columns denote

1. Word form (e.g. "dogs").
1. Features separated by spaces (e.g. "WORD=dogs PREV_WORD=the").
1. lemma (e.g. "dog").
1. Label (e.g. "NN").
1. Annotations (arbitrary text not containing tabulators).

None of the fields can contain tabulators.

Consequtive sentences are separated by one or more empty lines.

All fields have to be non-empty. The underscore (_) can be used to denote a field with empty value.