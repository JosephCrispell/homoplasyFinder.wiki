### The FASTA file
A FASTA file is a standard formatted file for storing nucleotide sequence data. *HomoplasyFinder* requires the input FASTA file to be in the following format:
```
3 20
>Sequence1
TCTCATACATACATACATAC
>Sequence2
TCTCATACATACATACATAC
>Sequence3
TCTCATACATACATACATAC
```
The first line is **optional** and it contains the number of sequences and the number of sites stored in the file. The lines that follow contains the name and nucleotides associated with each sequence. Each sequence name must be preceded with ">" and must be unique. The nucleotides can be split across multiple lines.

---
### The Newick phylogenetic tree file
The Newick file is a standard formatted file for storing a phylogenetic tree. *HomoplasyFinder* requires a file containing only a single Newick formatted phylogenetic tree. **Importantly** the tip names in the Newick phylogenetic tree must exactly match those in the input FASTA file. Branch lengths aren't required to be present. The Newick formatted phylogeny can be split across multiple lines, and must end with a ";". *HomoplasyFinder* will work on a rooted phylogeny. A newick format always contains a root, which will be added arbitrarily on an unrooted phylogeny.