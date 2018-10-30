### Installing *HomoplasyFinder* in R:
```
# Install devtools package - necessary for installing homoplasyFinder
install.packages("devtools")

# Load devtools
library("devtools")

# Install homoplasyFinder
install_github("JosephCrispell/homoplasyFinder")

# !OPTIONAL! Install addTextLabels package - alternative to text() function that avoids overlapping labels
install_github("JosephCrispell/addTextLabels")
```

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

### *HomoplasyFinder* in the command line

*HomoplasyFinder* is a Java application that, while accessible from within R, can easily be executed without R. If you've got Java installed, and you downloaded the [jar tool](https://github.com/JosephCrispell/homoplasyFinder/blob/master/inst/java/HomoplasyFinder.jar?raw=true), example [sequences](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.fasta) and [tree](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.tree), you can run *HomoplasyFinder* with the following commands:
```
java -jar HomoplasyFinder.jar --fasta example.fasta --tree example.tree
```
There are a number of command line options:
```
Necessary command line arguments:
	--fasta [fullPathToFASTAFile]	The input FASTA containing a nucleotide alignment (sequential format)
	--tree [fullPathToTreeFile]	The input Newick formatted tree file

Optional command line arguments:
	--verbose		A flag to turn on detailed progress information
	--createFasta		A flag to create a FASTA file without inconsistent sites
	--createAnnotatedTree	A flag to create an annotated Newick formatted tree file
	--includeConsistent	A flag to include information about sites that are consistent (non-homoplasious) in report
	--multithread		A flag to turn on multithreading
	--help			A flag to print this information and exit
```

### *HomoplasyFinder* with a GUI
For anyone not keen on R or the command line, I've created a graphical user interface (GUI) for *HomoplasyFinder*. Once you've download the version of *HomoplasyFinder* that has the [GUI](https://github.com/JosephCrispell/Java/blob/master/ExecutableJarFiles/HomoplasyFinder-GUI.jar?raw=true), along with the [sequences](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.fasta) and [phylogenetic tree](https://raw.githubusercontent.com/JosephCrispell/homoplasyFinder/master/inst/extdata/example.tree). Just double click on the HomoplasyFinder-GUI.jar file and get started!