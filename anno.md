
Truvari annotations:
        gcpct, gtcnt, trf

# truvari anno gcpct
```
usage: truvari anno gcpct [-h] [-i INPUT] [-o OUTPUT] -r REFERENCE

Annotates GC content of SVs

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        VCF to annotate (stdin)
  -o OUTPUT, --output OUTPUT
                        Output filename (stdout)
  -r REFERENCE, --reference REFERENCE
                        Reference fasta
```

# truvari anno gtcnt
```
usage: truvari anno gtcnt [-h] [-i INPUT] [-o OUTPUT]

Annotates GTCounts of alleles

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        VCF to annotate (stdin)
  -o OUTPUT, --output OUTPUT
                        Output filename (stdout)
```
What it does

# truvari anno trf
Requirements (link to the trf executable)
TRF:
        Put trf executable in your environment or point to it with command XYZ
        Lots of stuff about how this analysis is actually done

To use the -R and annotate reference things, see creating an annotation source.
```
usage: truvari anno trf [-h] [-i INPUT] [-o OUTPUT] [-e EXECUTABLE] [-f] [-m MIN_LENGTH]
           [-b BESTN] [-t TRF_PARAMS] [-R REF_BED] [-r REF] [-l] [--debug]

 Wrapper around TRF to annotate a VCF 

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        VCF to annotate (stdin)
  -o OUTPUT, --output OUTPUT
                        Output filename (stdout)
  -e EXECUTABLE, --executable EXECUTABLE
                        Path to tandem repeat finder (trf409.linux64)
  -f, --full            Write full trf output to entries
  -m MIN_LENGTH, --min-length MIN_LENGTH
                        Minimum size of entry to annotate (50)
  -b BESTN, --bestn BESTN
                        Top trf hits to report (5)
  -t TRF_PARAMS, --trf-params TRF_PARAMS
                        Default parameters to send to tr (2 7 7 80 10 50 500
                        -m -f -h -d -ngs)
  -R REF_BED, --ref-bed REF_BED
                        Reference bed of tandem repeat regions
  -r REF, --ref REF     Reference fasta file (use with -R)
  -l, --layered         (non-functional)
  --debug               Verbose logging
```