## Bed-like reference annotations 
Download the track for your reference - or whatever data you want?
The format is
Chromosome Start End *INFOFIELDS

Where each infofield is some annotation you want to add to the vcf

For example
```
##INFO=<ID=GENE,Number=.,Type=Float,Description="Gene intersecting something">
```
The Number and Type will automatically format the columns in the *INFOFields