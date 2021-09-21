Better formatted help is available by looking at
```python
import truavri
help(truvari)
```

<a id="truvari"></a>

# truvari

Full documentation at https://github.com/spiralgenetics/truvari/wiki

See help() of specific functions / objects for details

functions:
allele_freq_annos, cmd_exe, copy_entry, create_pos_haplotype, entry_boundaries,
entry_create_haplotype, entry_gt_comp, entry_is_present, entry_pctsim,
entry_reciprocal_overlap, entry_same_variant_type, entry_size,
entry_size_similarity, entry_to_key, entry_variant_type, fetch_coords,
filter_value, get_gt, get_scalebin, get_sizebin, get_svtype, make_interval_tree,
match_sorter, overlaps, reciprocal_overlap, restricted_float, setup_logging,
setup_progressbar, sizesim, vcf_to_df, weighted_score

dynamic objects:
GT, GenomeTree, LogFileStderr, SV

static objects:
HEADERMAT - regular expression of vcf header INFO/FORMAT fields with groups
MATCHRESULT - named tuple of match files
QUALBINS - 0-100 quality score bin strings (step size 10)
SVTYTYPE - pandas.CategoricalDtype of SV enum
SZBINMAX - integer list of maximum size for size bins
SZBINS - string list of size bins
SZBINTYPE - pandas.CategoricalDtype of SZBINS

<a id="truvari.__main__"></a>

# truvari.\_\_main\_\_

Truvari main entrypoint

<a id="truvari.__main__.version"></a>

#### version

```python
def version(args)
```

Print the version

<a id="truvari.__main__.main"></a>

#### main

```python
def main()
```

Main entrypoint for truvari tools

<a id="truvari.annos"></a>

# truvari.annos

annotation modules

<a id="truvari.annos.af_calc"></a>

# truvari.annos.af\_calc

Extra methods for calculating Allele Fequency annotations
Calculations are python implementations of bcftools +fill_tags
(https://samtools.github.io/bcftools/) Results are within 1e-6
difference of bcftools +fill_tags

<a id="truvari.annos.af_calc.calc_hwe"></a>

#### calc\_hwe

```python
def calc_hwe(nref, nalt, nhet)
```

Calculate Hardy Weinberg equilibrium and excess heterozygosity

Parameters
----------
nref : int
    Number of reference alleles
nalt : int
    Number of alternate alleles
nhet :
    Number of heterozygous sites

Returns
-------
tuple : (float, float)
    The HWE and ExcHet calculated

<a id="truvari.annos.af_calc.allele_freq_annos"></a>

#### allele\_freq\_annos

```python
def allele_freq_annos(entry, samples=None)
```

Calculate allele annotations for a VCF Entry

Parameters
----------
entry : pysam.VariantRecord
    Entry with samples to parse
samples : list of strings, optional
    Subset of samples from the entry over which to calculate annos

Returns
-------
dict : floats
    AF: allele frequency
    MAF: minor allele frequency
    ExcHet: excess heterozygosity
    HWE: hardy weinberg equilibrium
    AC: allele count
    MAC: minor allele count

<a id="truvari.annos.gccontent"></a>

# truvari.annos.gccontent

Annotates GC content of SVs

<a id="truvari.annos.gccontent.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.annos.gccontent.edit_header"></a>

#### edit\_header

```python
def edit_header(my_vcf)
```

Add INFO for new fields to vcf

<a id="truvari.annos.gccontent.add_gcpct"></a>

#### add\_gcpct

```python
def add_gcpct(vcf, ref, n_header=None)
```

Adds GCPCT to each entry in VCF and yields them

<a id="truvari.annos.gccontent.gcpct_main"></a>

#### gcpct\_main

```python
def gcpct_main(cmdargs)
```

Main method

<a id="truvari.annos.grm"></a>

# truvari.annos.grm

Maps graph edge kmers with BWA to assess Graph Reference Mappability

<a id="truvari.annos.grm.make_kmers"></a>

#### make\_kmers

```python
def make_kmers(ref, entry, kmer=25)
```

Make ref/alt kmers
kmer should be half the kmer size you're actually trying to make
Returns 4 kmers
ref up, ref dn, alt up, alt dn

<a id="truvari.annos.grm.cig_pctsim"></a>

#### cig\_pctsim

```python
def cig_pctsim(cigar)
```

Cheap way to count how many non-matches there are.
Note M just means the bases are Matched up in the alignment,
not that the matched bases are the same. Therfore, M's could
be "mis-matches".

<a id="truvari.annos.grm.map_stats"></a>

#### map\_stats

```python
def map_stats(aligner, kmer, chrom=None, pos=None)
```

Maps the kmer and returns the
max/min
if chrom/pos is provided:
    remove any hits that maps over this position. This is a filter of the reference - we want to know where *else* it hits

<a id="truvari.annos.grm.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Argument parsing

<a id="truvari.annos.grm.parse_infos"></a>

#### parse\_infos

```python
def parse_infos(infos)
```

Convert INFO field to dict

<a id="truvari.annos.grm.line_to_entry"></a>

#### line\_to\_entry

```python
def line_to_entry(fields)
```

Replicate pysam entries, but lighter

<a id="truvari.annos.grm.read_vcf_lines"></a>

#### read\_vcf\_lines

```python
def read_vcf_lines(ref_name, start, stop)
```

Faster VCF parsing

<a id="truvari.annos.grm.process_entries"></a>

#### process\_entries

```python
def process_entries(ref_section)
```

Calculate GRMs for a set of vcf entries

<a id="truvari.annos.grm.ref_ranges"></a>

#### ref\_ranges

```python
def ref_ranges(reference, chunk_size=10000000)
```

Chunk reference into pieces

<a id="truvari.annos.grm.bed_ranges"></a>

#### bed\_ranges

```python
def bed_ranges(bed, chunk_size=10000000)
```

Chunk bed ranges into pieces

<a id="truvari.annos.grm.grm_main"></a>

#### grm\_main

```python
def grm_main(cmdargs)
```

Builds a graph-genome from the vcf and reference,
creates the sets of kmers at edges in the graph
maps those kmers globally to the reference
reports mapping metrics

**Todo**:

  - document the bwa package and how to install
  - better column names along with documentation

<a id="truvari.annos.gtcnt"></a>

# truvari.annos.gtcnt

Annotates GTCounts of alleles

<a id="truvari.annos.gtcnt.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.annos.gtcnt.edit_header"></a>

#### edit\_header

```python
def edit_header(my_vcf)
```

Add INFO for new field to vcf

<a id="truvari.annos.gtcnt.add_gtcnt"></a>

#### add\_gtcnt

```python
def add_gtcnt(vcf, n_header=None)
```

Adds GTCNT to each entry in VCF and yields them

<a id="truvari.annos.gtcnt.gtcnt_main"></a>

#### gtcnt\_main

```python
def gtcnt_main(cmdargs)
```

Main method

<a id="truvari.annos.hompct"></a>

# truvari.annos.hompct

Calcluate the the Hom / (Het + Hom) of variants in the region of SVs
Requires the VCF to contain SVs beside SNPs/Indels

<a id="truvari.annos.hompct.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.annos.hompct.hompct_main"></a>

#### hompct\_main

```python
def hompct_main(cmd_args)
```

Main

<a id="truvari.annos.numneigh"></a>

# truvari.annos.numneigh

For every call within size boundaries,
Add NumNeighbors info field of how many calls are within the distance
Add NeighId clustering field in the same chained neighborhood
For example,
-- is a call, refdist is 2
     - - -   -    - -
nn:  1 2 1   0    1 1
id:  0 0 0   1    2 2

<a id="truvari.annos.numneigh.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.annos.numneigh.NeighAnno"></a>

## NeighAnno Objects

```python
class NeighAnno()
```

Annotates a vcf with Neighbor information

<a id="truvari.annos.numneigh.NeighAnno.__init__"></a>

#### \_\_init\_\_

```python
def __init__(in_vcf, out_vcf, refdist=1000, sizemin=50, passonly=False)
```

initialize

<a id="truvari.annos.numneigh.NeighAnno.edit_header"></a>

#### edit\_header

```python
def edit_header()
```

Add INFO for new fields to vcf

<a id="truvari.annos.numneigh.NeighAnno.overlaps"></a>

#### overlaps

```python
def overlaps(range1, range2)
```

Check if two ranges overlap

<a id="truvari.annos.numneigh.NeighAnno.output"></a>

#### output

```python
def output(entry, neigh_cnt)
```

Annotate and write an entry

<a id="truvari.annos.numneigh.NeighAnno.flush_push_stack"></a>

#### flush\_push\_stack

```python
def flush_push_stack(cur_range)
```

Pop/output entries in stack

<a id="truvari.annos.numneigh.NeighAnno.chrom_end_flush"></a>

#### chrom\_end\_flush

```python
def chrom_end_flush()
```

Pop/output all entries in a stack

<a id="truvari.annos.numneigh.NeighAnno.run"></a>

#### run

```python
def run()
```

Find neighbors through a vcf

<a id="truvari.annos.numneigh.numneigh_main"></a>

#### numneigh\_main

```python
def numneigh_main(args)
```

Main

<a id="truvari.annos.remap"></a>

# truvari.annos.remap

Remap VCF'S alleles sequence to the reference to annotate REMAP

novel - Allele has no hits in reference
tandem - Allele's closest hit is within len(allele) bp of the SV's position
interspersed - Allele's closest hit is not tandem
partial - Allele only has partial hit(s) less than --threshold

Which alleles and alignments to consider can be altered with:
--minlength - minimum SV length to considred (50)
--dist - For deletion SVs, do not consider alignments that hit within Nbp of the SV's position
        (a.k.a. alignments back to the source sequence) (10)
--threshold - Minimum percent of allele's sequence used by alignment to be considered (.8)

<a id="truvari.annos.remap.Remap"></a>

## Remap Objects

```python
class Remap()
```

Class for remapping annotation

<a id="truvari.annos.remap.Remap.__init__"></a>

#### \_\_init\_\_

```python
def __init__(in_vcf, reference, out_vcf="/dev/stdout", min_length=50, threshold=0.8, min_distance=10)
```

The setup

<a id="truvari.annos.remap.Remap.edit_header"></a>

#### edit\_header

```python
def edit_header(header=None)
```

Edits and holds on to the header

<a id="truvari.annos.remap.Remap.get_end"></a>

#### get\_end

```python
def get_end(pos, cigar)
```

Expand a cigar to get the end position?
And how much of the query is used?

<a id="truvari.annos.remap.Remap.remap_entry"></a>

#### remap\_entry

```python
def remap_entry(entry, threshold=.8)
```

Map a sequence and return the information from it

<a id="truvari.annos.remap.Remap.annotate_entry"></a>

#### annotate\_entry

```python
def annotate_entry(entry)
```

Annotates entries in the vcf and writes to new vcf

<a id="truvari.annos.remap.Remap.annotate_vcf"></a>

#### annotate\_vcf

```python
def annotate_vcf()
```

Annotates the vcf and writes to new vcf

<a id="truvari.annos.remap.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Argument parsing

<a id="truvari.annos.remap.remap_main"></a>

#### remap\_main

```python
def remap_main(cmdargs)
```

Program's entry point

<a id="truvari.annos.repmask"></a>

# truvari.annos.repmask

Wrapper around RepeatMasker to annotate insertion sequences in a VCF

<a id="truvari.annos.repmask.paren_int"></a>

#### paren\_int

```python
def paren_int(number)
```

returns an integer from a string "([0-9]+)"

<a id="truvari.annos.repmask.RepMask"></a>

## RepMask Objects

```python
class RepMask()
```

Class for RepeatMasker annotation

<a id="truvari.annos.repmask.RepMask.__init__"></a>

#### \_\_init\_\_

```python
def __init__(in_vcf, out_vcf="/dev/stdout", executable="RepeatMasker", min_length=50, max_length=50000, threshold=0.8, rm_params=DEFAULTPARAMS, threads=1)
```

The setup

<a id="truvari.annos.repmask.RepMask.edit_header"></a>

#### edit\_header

```python
def edit_header(header=None)
```

Edits and holds on to the header

<a id="truvari.annos.repmask.RepMask.extract_seqs"></a>

#### extract\_seqs

```python
def extract_seqs(fout=None)
```

Create the fasta file of all the sequences
Returns the fasta file

<a id="truvari.annos.repmask.RepMask.parse_output"></a>

#### parse\_output

```python
@staticmethod
def parse_output(faout)
```

Parses the RepeatMasker output

<a id="truvari.annos.repmask.RepMask.annotate_seqs"></a>

#### annotate\_seqs

```python
def annotate_seqs(fasta)
```

Runs repeat masker on a fasta
Parses the {fasta}.out
Returns dict of {entry_pos_id: [{hitdict}, ...], ...}

<a id="truvari.annos.repmask.RepMask.annotate_entry"></a>

#### annotate\_entry

```python
def annotate_entry(entry, hits)
```

Annotates a single entry with given hits

<a id="truvari.annos.repmask.RepMask.annotate_vcf"></a>

#### annotate\_vcf

```python
def annotate_vcf()
```

Annotates entries in the vcf and writes to new vcf

<a id="truvari.annos.repmask.RepMask.edit_entry"></a>

#### edit\_entry

```python
def edit_entry(entry, rm_hit)
```

puts the annos in vcf entry
return the edited entry

<a id="truvari.annos.repmask.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.annos.repmask.rmk_main"></a>

#### rmk\_main

```python
def rmk_main(cmdargs)
```

Main

<a id="truvari.annos.svinfo"></a>

# truvari.annos.svinfo

Adds SVTYPE and SVLEN INFO fields

<a id="truvari.annos.svinfo.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.annos.svinfo.edit_header"></a>

#### edit\_header

```python
def edit_header(my_vcf)
```

Add INFO for new fields to vcf

<a id="truvari.annos.svinfo.svinfo_main"></a>

#### svinfo\_main

```python
def svinfo_main(cmdargs)
```

Main method

<a id="truvari.annos.trf"></a>

# truvari.annos.trf

Intersect vcf with reference simple repeats and report
how the an alternate allele affects the copies using TRF

<a id="truvari.annos.trf.fetch_simple_repeats"></a>

#### fetch\_simple\_repeats

```python
def fetch_simple_repeats(chrom, start, stop)
```

Parse a simple repeats bed file and yield them

<a id="truvari.annos.trf.process_entries"></a>

#### process\_entries

```python
def process_entries(ref_section)
```

Process vcf lines from a reference section

<a id="truvari.annos.trf.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.annos.trf.TRFAnno"></a>

## TRFAnno Objects

```python
class TRFAnno()
```

Class for trf annotation

<a id="truvari.annos.trf.TRFAnno.__init__"></a>

#### \_\_init\_\_

```python
def __init__(executable="trf409.linux64", trf_params="2 7 7 80 10 50 500 -m -f -h -d -ngs", tmpdir=None, simple_repeats=None, reference=None)
```

setup

<a id="truvari.annos.trf.TRFAnno.make_seq"></a>

#### make\_seq

```python
def make_seq(start, end, entry)
```

Make the haplotype sequence

<a id="truvari.annos.trf.TRFAnno.run_trf"></a>

#### run\_trf

```python
def run_trf(entries)
```

Given a list of entries, run TRF on each of them

<a id="truvari.annos.trf.TRFAnno.parse_output"></a>

#### parse\_output

```python
def parse_output()
```

Parse the outputs from trf, turn to a dictionary

<a id="truvari.annos.trf.TRFAnno.annotate"></a>

#### annotate

```python
def annotate(entry, key, new_header)
```

Edit the entry if it has a hit

<a id="truvari.annos.trf.edit_header"></a>

#### edit\_header

```python
def edit_header(header)
```

New VCF INFO fields

<a id="truvari.annos.trf.trf_main"></a>

#### trf\_main

```python
def trf_main(cmdargs)
```

TRF annotation

<a id="truvari.annotation"></a>

# truvari.annotation

Wrapper around the different annotations available

<a id="truvari.annotation.parseArgs"></a>

#### parseArgs

```python
def parseArgs(args)
```

Argument parsing

<a id="truvari.annotation.anno_main"></a>

#### anno\_main

```python
def anno_main(args)
```

Simple wrapper around the main

<a id="truvari.bench"></a>

# truvari.bench

Structural variant caller comparison tool
Given a benchmark and callset, calculate the recall/precision/f-measure

<a id="truvari.bench.StatsBox"></a>

## StatsBox Objects

```python
class StatsBox(OrderedDict)
```

Make a blank stats box for counting TP/FP/FN and calculating performance

<a id="truvari.bench.StatsBox.calc_performance"></a>

#### calc\_performance

```python
def calc_performance(peek=False)
```

Calculate the precision/recall

<a id="truvari.bench.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.bench.edit_header"></a>

#### edit\_header

```python
def edit_header(my_vcf)
```

Add INFO for new fields to vcf
`Probably` want to put in the PG whatever, too

<a id="truvari.bench.annotate_tp"></a>

#### annotate\_tp

```python
def annotate_tp(entry, match_result)
```

Add the matching annotations to a vcf entry
match_score, match_pctsim, match_pctsize, match_ovlpct, match_szdiff, \
                match_stdist, match_endist, match_entry

<a id="truvari.bench.check_params"></a>

#### check\_params

```python
def check_params(args)
```

Checks parameters as much as possible.
All errors are written to stderr without logging since failures mean no output

<a id="truvari.bench.check_sample"></a>

#### check\_sample

```python
def check_sample(vcf_fn, sampleId=None)
```

Return the given sampleId from the var_file
if sampleId is None, return the first sample
if there is no first sample in the var_file, raise an error

<a id="truvari.bench.check_inputs"></a>

#### check\_inputs

```python
def check_inputs(args)
```

Checks the inputs against the arguments as much as possible before creating any output

**Returns**:

  vcf_bse

<a id="truvari.bench.setup_outputs"></a>

#### setup\_outputs

```python
def setup_outputs(args)
```

Makes all of the output files
return a ... to get to each of the

<a id="truvari.bench.filter_call"></a>

#### filter\_call

```python
def filter_call(entry, sizeA, sizemin, sizemax, no_ref, passonly, outputs, base=True)
```

Given an entry, the parse_args arguments, and the entry's size
check if it should be excluded from further analysis

<a id="truvari.bench.write_fn"></a>

#### write\_fn

```python
def write_fn(base_entry, outputs)
```

Write an entry to the false_negative output

<a id="truvari.bench.match_calls"></a>

#### match\_calls

```python
def match_calls(base_entry, comp_entry, astart, aend, sizeA, sizeB, regions, reference, args, outputs)
```

Compare the base and comp entries.
We provied astart...sizeA because we've presumably calculated it before
Note - This is the crucial component of matching.. so needs to be better
pulled apart for reusability and put into comparisons

<a id="truvari.bench.output_base_match"></a>

#### output\_base\_match

```python
def output_base_match(base_entry, num_neighbors, thresh_neighbors, myid, matched_calls, outputs)
```

Writes a base call after it has gone through matching

<a id="truvari.bench.report_best_match"></a>

#### report\_best\_match

```python
def report_best_match(base_entry, num_neighbors, thresh_neighbors, myid, matched_calls, outputs, args)
```

Pick and record the best base_entry

<a id="truvari.bench.parse_fps"></a>

#### parse\_fps

```python
def parse_fps(matched_calls, tot_comp_entries, regions, args, outputs)
```

Report all the false-positives and comp filered calls

<a id="truvari.bench.close_outputs"></a>

#### close\_outputs

```python
def close_outputs(outputs)
```

Close all the files

<a id="truvari.bench.bench_main"></a>

#### bench\_main

```python
def bench_main(cmdargs)
```

Main entry point for running Truvari Benchmarking

<a id="truvari.collapse"></a>

# truvari.collapse

Structural variant collapser

Will collapse all variants within sizemin/max that match over thresholds
All variants outside size boundaries will be placed into the output

<a id="truvari.collapse.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.collapse.output_edit_header"></a>

#### output\_edit\_header

```python
def output_edit_header(my_vcf, header=None)
```

Add INFO for new fields to vcf
`Probably` want to put in the PG whatever, too

<a id="truvari.collapse.collapse_edit_header"></a>

#### collapse\_edit\_header

```python
def collapse_edit_header(my_vcf)
```

Add output_edit_header and info lines from truvari bench

<a id="truvari.collapse.check_params"></a>

#### check\_params

```python
def check_params(args)
```

Checks parameters as much as possible.
All errors are written to stderr without logging since failures mean no output

<a id="truvari.collapse.setup_outputs"></a>

#### setup\_outputs

```python
def setup_outputs(args)
```

Makes all of the output files
return a ... to get to each of the

<a id="truvari.collapse.match_calls"></a>

#### match\_calls

```python
def match_calls(base_entry, comp_entry, astart, aend, sizeA, sizeB, reference, args)
```

Compare the base and comp entries.
We provied astart...sizeA because we've presumably calculated it before
Note - This is the crucial component of matching.. so needs to be better
pulled apart for reusability and put into comparisons

<a id="truvari.collapse.close_outputs"></a>

#### close\_outputs

```python
def close_outputs(outputs)
```

Close all the files

<a id="truvari.collapse.edit_collap_entry"></a>

#### edit\_collap\_entry

```python
def edit_collap_entry(entry, match, match_id, outputs)
```

Edit an entry that's going to be collapsed into another entry

<a id="truvari.collapse.hap_resolve"></a>

#### hap\_resolve

```python
def hap_resolve(entryA, entryB)
```

Returns true if the calls' genotypes suggest it can be collapsed
i.e. if either call is HOM, they can't be collapsed.
If calls are on the same haplotype (1/0 & 1/0), they cannot be collapsed

<a id="truvari.collapse.select_best"></a>

#### select\_best

```python
def select_best(neighs)
```

Remove all but the single best neighbor from the list of neighs in-place

<a id="truvari.collapse.edit_output_entry"></a>

#### edit\_output\_entry

```python
def edit_output_entry(entry, neighs, match_id, hap, outputs, nullconso=None)
```

Edit the representative entry that's going to placed in the output vcf
If hap, consolidate with haplotype mode and edit the neighs in-place
down to only the single best match.
Force is a set of FORMAT fields that will be checked for nulls and will overwrite between entries

<a id="truvari.collapse.find_neighbors"></a>

#### find\_neighbors

```python
def find_neighbors(base_entry, match_id, reference, matched_calls, args, outputs)
```

Find all matching neighbors of a call
returns a list of (edited_neighbors, match_id,

<a id="truvari.collapse.select_maxqual"></a>

#### select\_maxqual

```python
def select_maxqual(entry, neighs)
```

Swap the entry with the one containing the call with the maximum quality score

<a id="truvari.collapse.select_common"></a>

#### select\_common

```python
def select_common(entry, neighs)
```

Swap the entry with the one containing the highest MAC

<a id="truvari.collapse.collapse_main"></a>

#### collapse\_main

```python
def collapse_main(cmdargs)
```

Main entry point for running Truvari collapse

<a id="truvari.comparisons"></a>

# truvari.comparisons

Collection of methods with event helpers
that compare events, coordinates, or transform vcf entries

<a id="truvari.comparisons.entry_is_present"></a>

#### entry\_is\_present

```python
def entry_is_present(entry, sample=None)
```

Checks if entry's sample genotype is present and is heterozygous or homozygous (a.k.a. present)

Parameters
----------
entry : pysam.VariantRecord
    entry to check
sample : string, optional
    sample name

Returns
-------
boolean
    True if variant is present in the sample

<a id="truvari.comparisons.entry_to_key"></a>

#### entry\_to\_key

```python
def entry_to_key(source, entry)
```

Turn a vcf entry into a hashable key using the 'source' (base/comp) to separate the two
helpful for not re-using variants
BUG: if a caller redundantly calls a variant exactly the same. It will be collapsed here

Parameters
----------
source : string
    string to identify vcf from which this entry originates
entry : pysam.VariantRecord
    entry to stringify

Returns
-------
string : hashable string uniquely identifying the variant

<a id="truvari.comparisons.sizesim"></a>

#### sizesim

```python
def sizesim(sizeA, sizeB)
```

Calculate the size similarity percent for two sizes

Parameters
----------
sizeA : int
    first size
sizeB : int
    second size

Returns
-------
float : size similarity percent

<a id="truvari.comparisons.entry_size_similarity"></a>

#### entry\_size\_similarity

```python
def entry_size_similarity(entryA, entryB)
```

Calculate the size similarity percent for two entries

Parameters
----------
entryA : pysam.VariantRecord
    first entry
entryB : pysam.VariantRecord
    second entry

Returns
-------
float : size similarity percent

<a id="truvari.comparisons.entry_gt_comp"></a>

#### entry\_gt\_comp

```python
def entry_gt_comp(entryA, entryB, sampleA=None, sampleB=None)
```

Compare the genotypes of two entries

Parameters
----------
entryA : pysam.VariantRecord
    first entry
entryB : pysam.VariantRecord
    second entry
sampleA : string, optional
    sample of entryA to check
sampleB: string, optional
    sample of entryB to check

Returns
-------
boolean

<a id="truvari.comparisons.create_pos_haplotype"></a>

#### create\_pos\_haplotype

```python
def create_pos_haplotype(chrom, a1_start, a1_end, a1_seq, a2_start, a2_end, a2_seq, ref, buf_len=0)
```

Create haplotypes of two allele's regions that are assumed to be overlapping

Parameters
----------
chrom : string
    Chromosome where alleles are located
a1_start : integer
    0-based position of first allele's start
a1_end : integer
    0-based position of first allele's  end
a1_seq : string
    First allele's sequene
a2_start : integer
    0-based position of second allele's start
a2_end : integer
    0-based position of second allele's  end
a2_seq : string
    Second allele's sequene
ref : pysam.FastaFile
    Reference genome
buf_len : float, optional
    Percent of selected region's range length to buffer

Returns
-------
tuple : (string, string)
    allele haplotype sequences created

<a id="truvari.comparisons.entry_create_haplotype"></a>

#### entry\_create\_haplotype

```python
def entry_create_haplotype(entryA, entryB, ref, use_ref_seq=False, buf_len=0)
```

Turn two entries into their haplotype sequence for comparison

Parameters
----------
entryA : pysam.VariantRecord
    first entry
entryB : pysam.VariantRecord
    second entry
ref : pysam.FastaFile
    Reference genome
use_ref_seq : boolean, optional
    If True, use the reference genome to get the sequence instead of the vcf entries
buf_len : float, optional
    Percent of selected region's range length to buffer

Returns
-------
tuple : (string, string)
    allele haplotype sequences created

<a id="truvari.comparisons.entry_pctsim"></a>

#### entry\_pctsim

```python
def entry_pctsim(entryA, entryB, ref, buf_len=0, use_lev=True)
```

Calculate similarity of two sequences' haplotype changes

Parameters
----------
entryA : pysam.VariantRecord
    first entry
entryB : pysam.VariantRecord
    second entry
ref : pysam.FastaFile
    Reference genome
buf_len : float, optional
    Percent of selected region's range length to buffer
use_lev : boolean, optional
    Use levenshtein distance by default. Set to False to use the faster edlib

Returns
-------
float : sequence similarity

<a id="truvari.comparisons.overlaps"></a>

#### overlaps

```python
def overlaps(s1, e1, s2, e2)
```

Check if two start/end ranges have overlap

Parameters
----------
s1 : int
    range 1 start
e1 : int
    range 1 end
s2 : int
    range 2 start
e2 : int
    range 2 end

Returns
-------
boolean

<a id="truvari.comparisons.entry_variant_type"></a>

#### entry\_variant\_type

```python
def entry_variant_type(entry)
```

How svtype is determined:
- Starts by trying to use INFO/SVTYPE
- If SVTYPE is unavailable, infer if entry is a insertion or deletion by
  looking at the REF/ALT sequence size differences
- If REF/ALT sequences are not available, try to parse the <INS>, <DEL>,
  etc from the ALT column.
- Otherwise, assume 'UNK'

Parameters
----------
entry : pysam.VariantRecord

Returns
-------
string : the determined svtype

<a id="truvari.comparisons.entry_same_variant_type"></a>

#### entry\_same\_variant\_type

```python
def entry_same_variant_type(entryA, entryB)
```

returns if entryA svtype == entryB svtype

Parameters
----------
entryA : pysam.VariantRecord
    first entry
entryB : pysam.VariantRecord
    second entry

Returns
-------
boolean

<a id="truvari.comparisons.fetch_coords"></a>

#### fetch\_coords

```python
def fetch_coords(lookup, entry, dist=0)
```

Get the minimum/maximum fetch coordinates to find all variants within dist of variant

Parameters
----------
lookup : dict
    genome tree build defaultdict with interevaltrees
entry : pysam.VariantRecord
    entry to build coords from
dist : integer
    distance buffer to add/subtract from the coords

Returns
-------
tuple : (int, int)
    the minimum/maximum fetch coordinates for the entry

<a id="truvari.comparisons.entry_boundaries"></a>

#### entry\_boundaries

```python
def entry_boundaries(entry)
```

Get the start/end of an entry and order (start < end)

Parameters
----------
entry : pysam.VariantRecord
    entry to get bounds

Returns
-------
tuple : (int, int)
    the entry's start/end boundaries

<a id="truvari.comparisons.entry_size"></a>

#### entry\_size

```python
def entry_size(entry)
```

Determine the size of the variant.

How size is determined:
- Starts by trying to use INFO/SVLEN
- If SVLEN is unavailable and ALT field is an SV (e.g. <INS>, <DEL>, etc),
  use abs(vcf.start - vcf.end). The INFO/END tag needs to be available,
  especially for INS.
- Otherwise, return the size difference of the sequence resolved call using
  abs(len(vcf.REF) - len(str(vcf.ALT[0])))

Parameters
----------
entry : pysam.VariantRecord
    entry to look at

Returns
-------
int :
    the entry's size

<a id="truvari.comparisons.weighted_score"></a>

#### weighted\_score

```python
def weighted_score(sim, size, ovl)
```

Unite the similarity measures and make a score
return (2*sim + 1*size + 1*ovl) / 3.0 scaled to 0-100

Parameters
----------
sim : float
    Sequence similarity
size : float
    Size similarity
ovl : float
    Reciprocal overlap

Returns
-------
float :
    The score

<a id="truvari.comparisons.reciprocal_overlap"></a>

#### reciprocal\_overlap

```python
def reciprocal_overlap(astart, aend, bstart, bend)
```

Calculates a reciprocal overlap for two ranges

Parameters
----------
astart : int
    First range's start position
aend : ing
    First range's end position
bstart : int
    Second range's start position
bend : int
    Second range's end position

Returns
-------
float :
    The reciprocal overlap

<a id="truvari.comparisons.entry_reciprocal_overlap"></a>

#### entry\_reciprocal\_overlap

```python
def entry_reciprocal_overlap(entry1, entry2)
```

Calculates a reciprocal overlap rule for two entries

Parameters
----------
entry1 : pysam.VariantRecord
    First entry
entry2 : pysam.VariantRecord
    Second entry

Returns
-------
float :
    The reciprocal overlap

<a id="truvari.comparisons.filter_value"></a>

#### filter\_value

```python
def filter_value(entry, values=None)
```

Returns if entry should be filtered given the filter values provided.
If values is None, assume that filter must have PASS or be blank '.'

Parameters
----------
entry : pysam.VariantRecord
    entry to check

Returns
-------
bool :
    True if entry should be filtered

<a id="truvari.comparisons.match_sorter"></a>

#### match\_sorter

```python
def match_sorter(candidates)
```

Sort a list of MATCHRESULT tuples inplace.

Parameters
----------
candidates : list of MATCHRESULT named tuples

<a id="truvari.comparisons.copy_entry"></a>

#### copy\_entry

```python
def copy_entry(entry, header)
```

Make a pysam.VariantRecord editable

Parameters
----------
entry : pysam.VariantRecord
    entry to make editable
header : pysam.VariantHeader
    header of output vcf

Returns
-------
pysam.VariantRecord : editable record

<a id="truvari.consistency_report"></a>

# truvari.consistency\_report

Over multiple vcfs, calculate their intersection/consistency.

Calls will match between VCFs if they have a matching key of:
    CHROM:POS ID REF ALT

<a id="truvari.consistency_report.parse_vcf"></a>

#### parse\_vcf

```python
def parse_vcf(fn)
```

Simple vcf reader

<a id="truvari.consistency_report.hash_list"></a>

## hash\_list Objects

```python
class hash_list(list)
```

A list that's hashable

<a id="truvari.consistency_report.hash_list.__hash__"></a>

#### \_\_hash\_\_

```python
def __hash__()
```

Only method needed

<a id="truvari.consistency_report.entry_key"></a>

#### entry\_key

```python
def entry_key(entry)
```

Turn a vcf entry into a key

<a id="truvari.consistency_report.read_files"></a>

#### read\_files

```python
def read_files(allVCFs)
```

Load all vcfs and count their number of entries

<a id="truvari.consistency_report.create_file_intersections"></a>

#### create\_file\_intersections

```python
def create_file_intersections(allVCFs)
```

Generate all possible intersections of vcfs

<a id="truvari.consistency_report.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

parse args

<a id="truvari.consistency_report.make_consistency_overlap"></a>

#### make\_consistency\_overlap

```python
def make_consistency_overlap(count_lookup, file_abscnt, allVCFs)
```

1 I want to make a key "101010" so that they can be viz'd easier
2 - I want to sort the count_lookup by their value so that we output them in order
The group

<a id="truvari.consistency_report.write_report"></a>

#### write\_report

```python
def write_report(total_unique_calls, allVCFs, file_abscnt, all_consistency, all_overlap)
```

Write the report

<a id="truvari.consistency_report.consistency_main"></a>

#### consistency\_main

```python
def consistency_main(args)
```

Run the program

<a id="truvari.genome_tree"></a>

# truvari.genome\_tree

Helper class to specify included regions of the genome when iterating events.

<a id="truvari.genome_tree.GenomeTree"></a>

## GenomeTree Objects

```python
class GenomeTree()
```

Helper class to specify included regions of the genome when iterating events.

<a id="truvari.genome_tree.GenomeTree.__init__"></a>

#### \_\_init\_\_

```python
def __init__(vcfA, vcfB, includebed=None, max_span=None)
```

init

<a id="truvari.genome_tree.GenomeTree.iterate"></a>

#### iterate

```python
def iterate(vcf_file)
```

Iterates a vcf and yields only the entries that overlap an 'include' region

<a id="truvari.genome_tree.GenomeTree.include"></a>

#### include

```python
def include(entry)
```

Returns if this entry's start and end are within a region that is to be included
Here overlap means lies completely within the boundary of an include region

<a id="truvari.genome_tree.make_interval_tree"></a>

#### make\_interval\_tree

```python
def make_interval_tree(vcf_file, sizemin=10, sizemax=100000, passonly=False)
```

Return a dictionary of IntervalTree for intersection querying
Return how many entries there are total in the vcf_file
Return how many entries pass filtering parameters in vcf_files

<a id="truvari.giab_report"></a>

# truvari.giab\_report

When running against GIAB SVs, we can make reports

<a id="truvari.giab_report.make_tech"></a>

#### make\_tech

```python
def make_tech(data)
```

Add tech and tech_str columns to the data frame

<a id="truvari.giab_report.make_giabreport"></a>

#### make\_giabreport

```python
def make_giabreport(args, stats_box)
```

Create summaries of the TPs/FNs

<a id="truvari.segmentation"></a>

# truvari.segmentation

Segmentation: Normalization of SVs into disjointed genomic regions

<a id="truvari.segmentation.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.segmentation.edit_header"></a>

#### edit\_header

```python
def edit_header(vcf)
```

Add new vcf header lines

<a id="truvari.segmentation.segment_main"></a>

#### segment\_main

```python
def segment_main(args)
```

Main entry point for running Segmentation

<a id="truvari.utils"></a>

# truvari.utils

Miscellaneous utilites for truvari

<a id="truvari.utils.restricted_float"></a>

#### restricted\_float

```python
def restricted_float(x, lower=0.0, upper=1.0)
```

Restrict float x to range (lower, upper). Raises argparse.ArgumentTypeError if float is out of range

Parameters
----------
x : float
    number to check
lower : float, optional
    lower limit (inclusive) of float range
upper : float, optional
    upper limit (inclusive of float range

Return
------
float : input float

<a id="truvari.utils.setup_progressbar"></a>

#### setup\_progressbar

```python
def setup_progressbar(size)
```

Return a formatted progress bar of size

Parameters
----------
size : int
    Number of elements in the progress bar

Returns
-------
progressbar.ProgressBar

<a id="truvari.utils.LogFileStderr"></a>

## LogFileStderr Objects

```python
class LogFileStderr()
```

Write to stderr and a file
Useful in conjunction with `setup_logging(stream=LogFileStderr('log.txt'))`

<a id="truvari.utils.LogFileStderr.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fn)
```

keep these props

<a id="truvari.utils.LogFileStderr.write"></a>

#### write

```python
def write(*args)
```

Write to both

<a id="truvari.utils.LogFileStderr.flush"></a>

#### flush

```python
def flush()
```

Flush both

<a id="truvari.utils.setup_logging"></a>

#### setup\_logging

```python
def setup_logging(debug=False, stream=sys.stderr, log_format="%(asctime)s [%(levelname)s] %(message)s")
```

Create default logger

Parameters
----------
debug : boolean, optional
    Set log-level to logging.DEBUG
stream : file handler, optional (sys.stderr)
    Where log is written
log_format : string, optional ("%(asctime)s [%(levelname)s] %(message)s")
    Format of log lines

<a id="truvari.utils.Alarm"></a>

## Alarm Objects

```python
class Alarm(Exception)
```

Alarm Class for command timeouts

<a id="truvari.utils.alarm_handler"></a>

#### alarm\_handler

```python
def alarm_handler(signum, frame=None)
```

Alarm handler for command timeouts

<a id="truvari.utils.cmd_exe"></a>

#### cmd\_exe

```python
def cmd_exe(cmd, timeout=-1, cap_stderr=True, pipefail=False)
```

Executes a command through the shell and captures the output while enabling
process handling with timeouts and keyboard interrupts.

Parameters
----------
cmd : string
    The command to be executed.
timeout : int
    Timeout for the command in minutes. So 1440 means 24 hours. -1 means never
cap_stderr : boolean
    If True, capture the stderr and return it as part of the returned cmd_results.
    Otherwise, stderr will be streamed through to the terminal
pipefail : boolean
    Set to True if the cmd contains pipes `|`

Returns
-------
namedtuple : ret_code, stdout, stderr, run_time
    ret_code : integer, exit code of the command
    stdout : string, captured standard output of the command
    stderr : binary string, captured standard error of the command
    run_time : datetime.timedelta, execution time

Examples
--------
    >>> import truvari
    >>> truvari.cmd_exe("ls")
    cmd_result(ret_code=0, stdout='anno_answers.vcf\nsegment.vcf\nx.py\n', stderr=b'',
     run_time=datetime.timedelta(microseconds=9452))

<a id="truvari.vcf2df"></a>

# truvari.vcf2df

Takes a vcf and creates a data frame. Can parse a bench output directory

<a id="truvari.vcf2df.GT"></a>

## GT Objects

```python
class GT(Enum)
```

Genotypes

<a id="truvari.vcf2df.SV"></a>

## SV Objects

```python
class SV(Enum)
```

SVtypes

<a id="truvari.vcf2df.get_svtype"></a>

#### get\_svtype

```python
def get_svtype(svtype)
```

Turn to an SV

Parameters
----------
svtype : string
    SVTYPE string to turn into SV object

Returns
-------
SV : enum

<a id="truvari.vcf2df.get_sizebin"></a>

#### get\_sizebin

```python
def get_sizebin(sz)
```

Bin a given size

Parameters
----------
sz : integer
    SVLEN to bin into the SZBINS

Returns
-------
SZBINS : string

<a id="truvari.vcf2df.get_gt"></a>

#### get\_gt

```python
def get_gt(gt)
```

Turn a genotype tuple into a GT object

Parameters
----------
gt : tuple (int, int)
    Genotype tuple

Returns
-------
GT : enum

<a id="truvari.vcf2df.get_scalebin"></a>

#### get\_scalebin

```python
def get_scalebin(x, rmin=0, rmax=100, tmin=0, tmax=100, step=10)
```

Scale variable x from rdomain to tdomain with step sizes
return key, index


Parameters
----------
x : number
    Number to scale
rmin : number, optional
    The minimum of the range of your measurement
rmax : number, optional
    The maximum of the range of your measurement
tmin : number, optional
    The minimum of the range of your desired target scaling
tmax : number, optional
    The maximum of the range of your measurement
step : number, optional
    The step size of bins of target range

Returns
-------
string : The bin-string of the scaled variable

<a id="truvari.vcf2df.get_files_from_truvdir"></a>

#### get\_files\_from\_truvdir

```python
def get_files_from_truvdir(directory)
```

Finds one of each of the files in the directory we're expection
Raises FileNotFoundError if they're not there or there are too many
return dictionary of file identifier and path (e.g. "tp-base": "dir/tp-base.vcf.gz")

<a id="truvari.vcf2df.vcf_to_df"></a>

#### vcf\_to\_df

```python
def vcf_to_df(fn, with_info=True, with_fmt=True, sample=0)
```

Parse a vcf file and turn it into a dataframe.
Tries its best to pull info/format tags from the sample information
For Formats with Number=G, append _ref, _het, _hom. For things with Number=A, append _ref, _alt
Specify which sample with its name or index in the VCF

Parameters
----------
fn : string
    File name of VCF to open and turn into a DataFrame
with_info : boolean, optional
    Add the INFO fields from the VCF to the DataFrame columns
with_fmt : boolean, optional
    Add the FORMAT fields from the VCF to the DataFrame columns
sample : int/string, optional
    Sample from the VCF to parse. Only used when with_fmt==True

Returns
-------
pandas.DataFrame : Converted VCF

<a id="truvari.vcf2df.parse_args"></a>

#### parse\_args

```python
def parse_args(args)
```

Pull the command line parameters

<a id="truvari.vcf2df.vcf2df_main"></a>

#### vcf2df\_main

```python
def vcf2df_main(args)
```

Main entry point for running DataFrame builder

