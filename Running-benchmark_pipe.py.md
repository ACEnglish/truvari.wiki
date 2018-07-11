In order to automatically run benchmarking over GIAB AJTrio Proband HG002 for SNPs, Indels, and SVs at multiple thresholds, use `benchmark_pipe.py`. Running this script requires both `truvari.py` and `rtg` to be present in your command-line environment.

This is recommended for variant detection algorithms that call the full size-spectrum of alleles.
An example commands is:

```bash
python ~/truvari/benchmark_pipe.py -a ~/data/giab_calls/HG002_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-22_v.3.3.2_highconf_triophased.vcf.gz -A ~/data/giab_calls/HG002_GRCh37_GIAB_highconf_CG-IllFB-IllGATKHC-Ion-10X-SOLID_CHROM1-22_v.3.3.2_highconf_noinconsistent.bed -b ~/data/giab_calls/HG002_SVs_Tier1_v0.6.vcf.gz -B ../../../giab_calls/HG002_SVs_Tier1_v0.6.bed -c ~/data/ajtrio/manual_builder/37/results/HG002.bg/variants.vcf.gz
```
The results are written to a set of output directories, annotated as follow.

| Folder Name            | Program | Params | Definition |
|------------------------|:-------:|------------|------------|
| results_large_hc       | Truvari |`--includebed {base-large-hc-region}` <br> `--passonly` | Tier1HQ SVs |                
| results_large_hc_gt    | Truvari |`--includebed {base-large-hc-region}` <br> `--passonly` <br> `--gtcomp` | Tier1HQ SVs with GT matching |
| results_large_hc_loose | Truvari |`--includebed {base-large-hc-region}` <br> `--passonly` <br> `--refdist 2000` <br> `--pctsim 0` | TierHQ SVs without sequence comparison and larger refdist allowed |
| results_large_all      | Truvari | None | Comparison against all GIAB SVs |
| results_small_hc       | RTG     |`-e {base-small-hc-region}` <br> `--squash-ploidy` <br> `--all-records` | HighConfidence SNPs/Indels |
| results_small_hc_gt    | RTG     |`-e {base-small-hc-region}` <br> `--all-records` | HighConfidence SNPs/Indels with GT matching |
| results_small_all      | RTG     |`--all-records` | All SNPs/Indels |

