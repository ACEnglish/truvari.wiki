Documentation In Progress

As described in the [[phab|phab]] documentation, a constraint on Truvari `bench` finding matches is that there needs to be some consistency in how the variants are represented. To help automate the process of running Truvari `phab` on a benchmarking result, we present the tool `rebench`. The first is the `--includebed`.  has a limitation

Quick Start
===========

After making a `bench` result:
```bash
truvari bench -b base.vcf.gz -c comp.vcf.gz -o result/
```
Use `rebench` on the `result/`
```bash
truvari rebench -r subset.bed -f ref.fa result/
```

Output
======
* `rebench.summary.json` - result of re-evaluating calls within the specified regions. Same structure as [[summary.json|bench#summaryjson]]
* `rebench.counts.txt` - Tab-delimited file with per-region variant counts
* `phab/` - Per-region results from variant re-evaluation

To see an example output, look at [test data](https://github.com/ACEnglish/truvari/tree/develop/repo_utils/test_files/rebench_data/bench_output_small)

Using `rebench.counts.txt`
==========================

Description of the columns. Quick example and figure.
| Column            | Description                             |
| ----------------- | --------------------------------------- |
| chrom             | Region's chromosome                     |
| start             | Region's start                          |
| end               | Region's end                            |
| reevaled          | Boolean for if region was re-evaluated  |
| base_count        | Number of base variants in region       |
| call_count        | Number of comparison variants in region |
| in_tp_base_count  | Input's True Positive base count        |
| in_tp_call_count  | Input's True Positive comparison count  |
| in_fp_count       | Input's false positive count            |
| in_fn_count       | Input's false negative count            |
| out_tp_base_count | Output's true positive base count       |
| out_tp_call_count | Output's true positive comparison count |
| out_fp_count      | Outputs false positive count            |
| out_fn_count      | Output's false negative count           |


`--use-original`
================

By default, `rebench` will use the base/comparison variants from the original `bench` results `tp-base.vcf.gz`, `fn.vcf.gz`, `tp-comp.vcf.gz`, and `fp.vcf.gz` as input for `phab`. However, this typically contains a filtered subset of variants originally provided to `bench` since `bench` does filtering such as `--sizemin` and `--passonly`. With the `--use-original` parameter, all of the original calls from the input vcfs are fetched. 


`--regions`
===========

This parameter specifies which regions to re-evaluate. If this is not provided, the original `bench` result's `--includebed` is used. If both are `--regions` and `--includebed` are provided, the `--regions` are subset to only those intersecting `--includebed`.

Note that the larger these regions are the slower MAFFT (used by `phab`) will run. Also, when performing the intersection as described above, there may be edge effects in the reported `rebench.summary.json`. For example, if a `--region` partially overlaps an `--includebed` region, you're may not be analyzing a subset of calls looked at during the original `bench` run. Therefore, the `*summary.json` should be compared with caution.

`--reference`
=============

By default, the reference is pulled from the original `bench` result's `params.json`. If reference wasn't used with `bench`, it must be specified with `rebench` as it's used to realign variants inside `phab`.
