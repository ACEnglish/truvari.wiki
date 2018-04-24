A frequent application of comparing SVs is to perform a 'bakeoff' of performance
between two SV programs against a single set of base calls.

Beyond looking at the Truvari results/report, you may like to investigate what calls
are different between the programs.

Below is a set of scripts that may help you generate those results. For our examples,
we'll be comparing arbitrary programs Asvs and Bsvs aginst base calls Gsvs.

_Note_ - This uses [vcftools](http://vcftools.sourceforge.net/).

Generate the Truvari report for Asvs and Bsvs.
----------------------------------------------

```
$ ./truvari.py -b Gsvs.vcf.gz -c Asvs.vcf.gz -o cmp_A/
$ ./truvari.py -b Gsvs.vcf.gz -c Bsvs.vcf.gz -o cmp_B/
```

Combine the TPs within each report.
-----------------------------------

```
$ cd cmp_A/
$ paste <(grep -v "#" tp-base.vcf) <(grep -v "#" tp-call.vcf) > combined_tps.txt
$ cd ../cmp_B/
$ paste <(grep -v "#" tp-base.vcf) <(grep -v "#" tp-call.vcf) > combined_tps.txt
```

Grab the FNs missed by only one program.
----------------------------------------

```
$ vcf-concat cmp_A/fn.vcf cmp_B/fn.vcf | sort | uniq -c | sort -nr | grep "^ *1 " | grep -v "#" | cut -f3 > missed_names.txt
```

Pull the TPs sets' difference.
---------------------------------

```
$ cat missed_names.txt | xargs -I {} grep {} cmp_A/tp-base.vcf > missed_by_B.txt
$ cat missed_names.txt | xargs -I {} grep {} cmp_B/tp-base.vcf > missed_by_A.txt
```

To look at the base-calls that Bsvs found, but Asvs didn't, run `cut -f1-12 missed_by_A.txt`.

To look at the Asvs that Bsvs didn't find, run `cut -f13- missed_by_B.txt`.

Calculate the overlap.
----------------------

One may wish for summary numbers of how many calls are shared/unique between the two programs.

You can run `vcf-compare` over the tp-base.vcfs after running `bgzip` and `tabix`.

Alternatively, Truvari has a program to help.

```
$ multi_venn.py cmp_A/tp-base.vcf cmp_B/tp-base.vcf
```

Example output:

```
#Files
#cmp_A/tp-base.vcf
#cmp_B/tp-base.vcf
Group	Total	FileName=pct_of_files_calls
11	2339 cmp_A/tp-base.vcf=49.37% cmp_B/tp-base.vcf=62.08%
10	2399 cmp_A/tp-base.vcf=50.63%
01	1429 cmp_B/tp-base.vcf=37.92%
```

This report says that 50.63% of the Asvs TPs are unique to it. Also, 62.08% of the Bsvs TPs are also found by Asvs.