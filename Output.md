## Understanding the outputs from *HomoplasyFinder*

### The results table
*HomoplasyFinder* will generate a file called `consistencyIndexReport_[DATE].txt`, containing the following table:

| Position | ConsistencyIndex | CountsACGT | MinimumNumberChangesOnTree |
| -------- |:----------------:|:----------:|:--------------------------:|
| 57       | 0.5              | 0:0:139:16 | 2                          |
| 179      | 0.5              | 0:151:0:4  | 2                          |
| 207      | 0.5              | 5:0:150:0  | 2                          |
| 241      | 0.5              | 6:149:0:0  | 2                          |
| 339      | 0.5              | 0:0:4:151  | 2                          |
| 534      | 0.5              | 152:0:0:3  | 2                          |
| 559      | 0.5              | 0:0:2:153  | 2                          |
| 689      | 0.5              | 16:139:0:0 | 2                          |
| 696      | 0.5              | 5:150:0:0  | 2                          |
| 771      | 0.5              | 0:6:0:149  | 2                          |

The above table provides details for each of the sites in the nucleotide alignment provided that were found to be inconsistent with the phylogeny provided.
