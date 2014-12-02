Welcome to the metamaps wiki!


Lists of examples 

***

Use `ls('package:MetamapsDB')` to list functions in the MetamapsDB package.




`lca`

Finds the lowest common ancestor (LCA) of two given taxon, doesnt work for >2 taxon; but you can use recursion to find the LCA of more 3 or more taxon

```R
lca1 = lca(taxon1 = '9606', taxon2='10090')$common.taxid
lca(taxon1=lca1, taxon2 = '9589')
```