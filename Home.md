Lists of functions and their uses

***

Use `ls('package:MetamapsDB')` to list functions in the MetamapsDB package.




* Lowest Common Ancestor
`lca()`

Finds the lowest common ancestor (LCA) of two given taxa, doesnt work for >2 taxon; 
but you can use recursion to find the LCA of more 3 or more taxon

```R
#Simple implementation
#eg. Find LCA of 3 taxon
#First finds LCA between 2 taxa
lca1 <- lca(taxon1 = '9606', taxon2='10090')$taxid

#Repeat with 3rd taxon
lca(taxon1=lca1, taxon2 = '9589')

#Using reduce

```