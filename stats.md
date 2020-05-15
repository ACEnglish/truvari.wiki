
# Running

```
usage: stats [-h] [-d DATAFRAME] [-o OUT] [--qmin QMIN] [--qmax QMAX]
             VCF [VCF ...]

VCF Stats for SVs with sizebins and svtypes

positional arguments:
  VCF                   VCFs to annotate (stdin)

optional arguments:
  -h, --help            show this help message and exit
  -d DATAFRAME, --dataframe DATAFRAME
                        Write dataframe joblib to file (None)
  -o OUT, --out OUT     Stats output file (/dev/stdout
  --qmin QMIN           Minimum QUAL score found in VCF (0)
  --qmax QMAX           Maximum QUAL score found in VCF (100)
  ```
  
# Example
`$ truvari stats tp-call.vcf.gz`

## How it works

```
data = numpy.zeros((len(SV),len(SZBINS),len(GT),len(QUALBINS)))
```

## Dataframe
just it's joblib