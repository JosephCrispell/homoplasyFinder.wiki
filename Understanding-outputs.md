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

The above table provides details for each of the sites in the nucleotide alignment provided that were found to be inconsistent with the phylogeny provided. Here's a description of each column:

1. `Position` - a 1-indexed position in the nucleotide alignment provided

2. `ConsistencyIndex` - the [consistency index](https://watermark.silverchair.com/20-4-406.pdf?token=AQECAHi208BE49Ooan9kkhW_Ercy7Dm3ZL_9Cf3qfKAc485ysgAAAk0wggJJBgkqhkiG9w0BBwagggI6MIICNgIBADCCAi8GCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMKSQ_nllVEDic-YzoAgEQgIICAIXBcXqLAIsF7BibuGViKKBTLwDT88vDxzLfUFEk041b4hGCT6yhF4Rm373_OzyumpTIcv7TdM0DA_OlXHiabyW5hhHPpxOmWeFVirFd7cMgJVIzjdIg1-2jXM1KQt1NcrkcvjPyiGfjfCBSn-F4k4vM16Y6-G-nkCnf8P4uBeYsgd8u7P604gEFqDg4VuU2cxBQKCB0FlfzG_QTCvK8lZlaaVoEUvN4o4Yv2BRC8qmYaf2lyqVF1x-eozlFB-OZvhQ9q1pxT1UNgevok5KgEpJsvTZ-rQtnBhfS6APumiF-eMqrrse4mbmmmmqcGYqz8h_iLnuBoU7JGQIYKlWyMXlyZLI7nRJGiieh002RnE8-OWcJGSaUI-yGENekJjpcaDBRF6sw4TrJC5jOcTXQfnYy-gxTjxA0Rgo_7MG28C90gVa5r3uovmEEsbzE7lYx8GiYOneLEAO0y1fdv7yvB9wCNO5ZKffitZanV0Tf-SHnWomGtw7fzzZc2QP_8wqer-00Sh6_M78g4LO1ErZdaQBP-Bfziidg8vXwmsM5ydo1uVNb5enqk5E_9yKkEjOU7lvLwLIBXU-G47F2UvZ7KAm3ka5Bc4xf8FuDcRsqZzGwJYHG-ZcVlI69JgN9NvYqbpv2xV0vjlLa524hnynz6pZn5J1bgUX9B75LRYUTVOrJ) of the current site

3. `CountsACGT` - a ":" delimited set of counts for the number of times each nucleotide (A-Adenine, C-Cytosine, G-Guanine, and T-Thymine) were found at the current position

4. `MinimumNumberChangesOnTree` - the minimum number of nucleotide changes required to occur along the branches of the phylogenetic tree provided to explain the pattern of nucleotides observed at the current position

Importantly, it is possible to retain all consistent positions in the results table using the `---includeConsistent` flag in the command line or the `includeConsistentSitesInReport` parameter for either the `runHomoplasyFinderJarTool()` or `runHomoplasyFinderInJava()` in R.