
Truvari annotations:
        gcpct, gtcnt, trf

# truvari anno gcpct

This will add an INFO tag `GCPCT` to each element in a VCF of the GC percent of the call's sequence.

For deletions, this is the GC percent of the reference range of the call. For insertions, the ALT sequence is analyzed.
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
This will add an INFO tag `GTCNT` to each element in a VCF with the count of genotypes found across all samples. The value is a list of Counts of genotypes for the allele across all samples (UNK, REF, HET, HOM). This is most useful for pVCFs.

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

# truvari anno trf
Adds a tandem-repeat annotation to each entry in your VCF.

This requires [trf executable](http://tandem.bu.edu/trf/trf.download.html), which can either be in your environment `$PATH` or can be directly pointed to through the command line parameters. Every entry will have the deleted or inserted sequence run through TRF, and the returned fields will be added to the entry's INFO fields.

Use the `--ref-bed` with a reference based truvari annotation track  (`resources/*simpleRepeat.truvari.txt.gz`). Any intersection to a known tandem repeat in the reference will also be added to the entry's INFO field. 

An additional INFO field `TRF_diffs` is populated where any tandem repeat motifs shared between the reference annotation and the TRF annotation over the entry's sequence are the same, we report the Alternate allele copy number difference from its reference SREP_repeat copy number. These numbers are reported 1-to-1 in the same order of `TRF_repeats`.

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