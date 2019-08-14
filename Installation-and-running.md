### Installing *HomoplasyFinder* in R:
```
# Install devtools package - necessary for installing homoplasyFinder
install.packages("devtools")

# Load devtools
library("devtools")

# Install homoplasyFinder
install_github("JosephCrispell/homoplasyFinder")

# !OPTIONAL! Install addTextLabels package - avoids overlapping text labels on plot
install_github("JosephCrispell/addTextLabels")
```

---
### Executing *HomoplasyFinder* in R:
```
# Find the FASTA and tree files attached to package
fastaFile <- system.file("extdata", "example.fasta", package = "homoplasyFinder")
treeFile <- system.file("extdata", "example.tree", package = "homoplasyFinder")

# Run the HomoplasyFinder jar tool
inconsistentPositions <- runHomoplasyFinderInJava(treeFile, fastaFile, workingDirectory)
 
# Get the current date
date <- format(Sys.Date(), "%d-%m-%y")

# Get the current working directory
workingDirectory <- paste0(getwd(), "/")
 
# Read in the output table
resultsFile <- paste0(workingDirectory, "consistencyIndexReport_", date, ".txt")
results <- read.table(resultsFile, header=TRUE, sep="\t", stringsAsFactors=FALSE)
 
# Read in the annotated tree
tree <- readAnnotatedTree(workingDirectory)
 
# Plot the annotated tree
plotAnnotatedTree(tree, inconsistentPositions, fastaFile)
```

---
### *HomoplasyFinder* in the command line

*HomoplasyFinder* is a Java application that, while accessible from within R, can easily be executed without R. If you've got Java installed, and you downloaded the [jar tool](https://github.com/JosephCrispell/homoplasyFinder/blob/master/inst/java/HomoplasyFinder.jar?raw=true), example [sequences](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.fasta) and [tree](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.tree), you can run *HomoplasyFinder* with the following commands:
```
java -jar HomoplasyFinder.jar --fasta example.fasta --tree example.tree
```
There are a number of command line options:
```
Necessary command line arguments:
	--tree [fullPathToTreeFile]	The input Newick formatted tree file
One of the following:
	--fasta [fullPathToFASTAFile]	The input FASTA containing a nucleotide alignment (sequential format)
	--presenceAbsence [fullPathToPresenceAbsenceFile]	The input CSV containing presence/absence matrix: (0=absent, 1=present
									start,end,isolateA,isolateB,isolateC,...
									7,53,1,0,1,...
									1045,1054,1,0,0,...

Optional command line arguments:
	--verbose		A flag to turn on detailed progress information
	--createFasta		A flag to create a FASTA file without inconsistent sites
	--createAnnotatedTree	A flag to create an annotated Newick formatted tree file
	--includeConsistent	A flag to include information about sites that are consistent (non-homoplasious) in report
	--multithread		A flag to turn on multithreading
	--help			A flag to print this information and exit
```

---
### *HomoplasyFinder* with a GUI
For anyone not keen on R or the command line, I've created a graphical user interface (GUI) for *HomoplasyFinder*. Once you've download the version of *HomoplasyFinder* that has the [GUI](https://github.com/JosephCrispell/Java/blob/master/ExecutableJarFiles/HomoplasyFinder-GUI.jar?raw=true), along with the [sequences](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.fasta) and [phylogenetic tree](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.tree). Just double click on the HomoplasyFinder-GUI.jar file and get started!

---
### Multithreading with *HomoplasyFinder*
It is possible to multithread with *HomoplasyFinder*. The main task for *HomoplasyFinder* is to calculate the consistency index of each site in the alignment, a task that can easily be done for multiple sites simultaneously. If you're analysing a very large dataset in *HomoplasyFinder* and it is taking a while (more than 30 seconds), you can try running *HomoplasyFinder* using multithreading using the `---multithread` flag in the command line or the `multithread` parameter in the `runHomoplasyFinderInJava()` or `runHomoplasyFinderJarTool()` R functions.

---
### Checking consistency of INDELs with *HomoplasyFinder*
It is now possible to calculate the consistency index of INDELs. An input file reporting the presence/absence of each INDEL is required instead of the FASTA nucleotide alignment file. Use the following to get started:
- In the command use `--presenceAbsence` to specify the full path to the presence/absence CSV formatted file
- In R you can set the `presenceAbsenceFile` parameter in either the `runHomoplasyFinderInJava()` or `runHomoplasyFinderJarTool()` functions
- With the GUI, just select a file by pressing the "Find presence/absence file" button.

Drop me a message or create an issue if you have any problems!