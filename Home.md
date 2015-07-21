#Usage

First step to set the url and port of where neo4j is hosted.

Begin by running `> connect(URL, port)` where URL is the location where the NEO4J graph database is hosted. 



# Lists of functions and their uses

Use `ls('package:MetamapsDB')` to list functions in the MetamapsDB package.

## Lowest Common Ancestor
`lca()`

Finds the lowest common ancestor (LCA) of two given taxa, only takes 2 taxa at time; 
but you can use recursion to find the LCA of more 3 or more taxon

```R
#Usage
#Use recurse=F to find out more about the LCA (applicable only when you have 2 taxa)
df <- lca(10090, 9606, recurse=F)

#              name  taxid       rank
#1 Euarchontoglires 314146 superorder

#Recursive method to find LCA of 3 or more taxa
#eg. Find LCA of 3 taxon

taxa = c(314146,9598,10090)
Reduce(f=lca, x=taxa, init=taxa[1])


```