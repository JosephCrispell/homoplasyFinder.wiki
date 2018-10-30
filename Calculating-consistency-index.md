### Calculating the *Consistency Index*

There is a really [nice paper](https://watermark.silverchair.com/20-4-406.pdf?token=AQECAHi208BE49Ooan9kkhW_Ercy7Dm3ZL_9Cf3qfKAc485ysgAAAk0wggJJBgkqhkiG9w0BBwagggI6MIICNgIBADCCAi8GCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMKSQ_nllVEDic-YzoAgEQgIICAIXBcXqLAIsF7BibuGViKKBTLwDT88vDxzLfUFEk041b4hGCT6yhF4Rm373_OzyumpTIcv7TdM0DA_OlXHiabyW5hhHPpxOmWeFVirFd7cMgJVIzjdIg1-2jXM1KQt1NcrkcvjPyiGfjfCBSn-F4k4vM16Y6-G-nkCnf8P4uBeYsgd8u7P604gEFqDg4VuU2cxBQKCB0FlfzG_QTCvK8lZlaaVoEUvN4o4Yv2BRC8qmYaf2lyqVF1x-eozlFB-OZvhQ9q1pxT1UNgevok5KgEpJsvTZ-rQtnBhfS6APumiF-eMqrrse4mbmmmmqcGYqz8h_iLnuBoU7JGQIYKlWyMXlyZLI7nRJGiieh002RnE8-OWcJGSaUI-yGENekJjpcaDBRF6sw4TrJC5jOcTXQfnYy-gxTjxA0Rgo_7MG28C90gVa5r3uovmEEsbzE7lYx8GiYOneLEAO0y1fdv7yvB9wCNO5ZKffitZanV0Tf-SHnWomGtw7fzzZc2QP_8wqer-00Sh6_M78g4LO1ErZdaQBP-Bfziidg8vXwmsM5ydo1uVNb5enqk5E_9yKkEjOU7lvLwLIBXU-G47F2UvZ7KAm3ka5Bc4xf8FuDcRsqZzGwJYHG-ZcVlI69JgN9NvYqbpv2xV0vjlLa524hnynz6pZn5J1bgUX9B75LRYUTVOrJ) that describes how to calculate the *Consistency Index* much better than I can. However, since *HomoplasyFinder* relies entirely upon the *Consistency Index* I think a brief description is necessary.

The *Consistency Index* is calculated on each site in the alignment independently. If we have a single phylogeny of 5 sequences:

```
1   3       4
|   |   5   |
 ---    |   |
  |      ---
  |       |     2
   -------      |
      |         |
       ---------
           |
```
For a single site in the alignment, the nucleotide present at one site in each sequence can be annotated onto the tips of the phylogeny.
```
A   A       A
|   |   G   |
 ---    |   |
  |      ---    
  |       |     T
   -------      |
      |         |
       ---------
           |
```
To calculate the *Consistency Index* the possible nucleotide set for each internal node on the phylogeny must be determined. There are two rules:
1. If the descendant nodes of an internal node **share** nucleotides, then the shared nucleotides will be assigned to current internal node
2. If the descendant nodes of an internal node **don't share** any nucleotides, then the nucleotides of each descendant node will be combined into a set and assigned to the current internal node

With these two rules, the possible nucleotides for the internal nodes for the current site can be assigned to the phylogeny:
```
A   A       A
|   |   G   |
 ---    |   |
  A      ---
  |      G,A    
  |       |     
   -------      T
      A         |
      |         |
       ---------
          A,T
           |
```
The minimum number of changes that are necessary to explain the pattern of nucleotides at the tips of the phylogeny, is equal to the number of times Rule 2 was true (twice).

For the current site the *Consistency Index* can be calculated using the following formula:
```
                     Number of nucleotides at site - 1   3 - 1    2
Consistency index =  --------------------------------- = ----- = --- = 1
                     Minimum number of changes on tree     2      2
```
A *Consistency Index* of one indicates that the nucleotides observed at the site are entirely consistent with the phylogeny. Values decreasing towards zero indicate increasingly more inconsistency, until zero which means the nucleotides at the site are entirely inconsistent with the current site.
