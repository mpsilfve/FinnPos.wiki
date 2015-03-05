### Usage

`finnpos-eval sys_data gold_data (model)`

### Purpose

Evaluate a tagged file against a gold standard file.

The data files `sys_data` and `gold_data` need to conform the the [FinnPos data format](https://github.com/mpsilfve/FinnPos/wiki/Data-formats). Additionally, they need to represent the same input data. that is their word forms need to agree. 

If a model is provided, `finnpos-eval` can provide statistics separately for in-vocabuary and out-of-vocabulary words.