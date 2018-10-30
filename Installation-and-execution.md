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
