This function looks for trios 

(ko1)--(cpd)--(ko2)--(cpd)--(ko3)

And returns summary statistics:

1. the combined expression levels of the KOs (based on contig in the maxDiversity region or read level analysis)
2. the number of contigs associated with this KO

Pre-run
```
OPTIONAL MATCH
    (ko:ko)--(c:contigs)
WITH•                                                                                                                         
    ko,
    count(DISTINCT c)                                                                 AS contigCount,
    reduce(sum=0, FPKM in extract(n in collect(DISTINCT c) |n.cDNAFPKM) | sum + FPKM) AS FPKM
SET
    ko.contigCount = contigCount,
    ko.expression  = FPKM
```