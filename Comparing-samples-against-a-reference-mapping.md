## File formats


By default, the classification jobs will generate two kinds of output: a kraken-style `kreport.txt` and classification information for each read (`.txt.gz`). These files mimic the output formats of Kraken 2.

For example, a job that classifies 10 samples and that has been given the flag `-o  -o s3://onr-emr/scratch/classified/cami2/plant_associated/rspc_gold_35_31_s7` will generate, for each sample S0, S1... the following files:

* `s3://onr-emr/scratch/classified/cami2/strain/rspc_gold_35_31_s7_c0.00_classified/sample=S0/` - containing individual read classifications
* `s3://onr-emr/scratch/classified/cami2/strain/rspc_gold_35_31_s7_c0.00_classified/S0_kreport.txt` - containing the summary report

This structure will be repeated for each confidence level (in the example 0.00).

Individual read classifications can get large, so we currently do not keep them in long term storage but delete them after a fixed period of time. (The rule is that everything in `scratch/` gets deleted after a certain number of days). 

## Comparing against the reference mapping (pre-Bracken)

The compare step compares a classification of an individual sample against a reference. It's possible to compare multiple classifications at once, so that e.g. multiple confidence scores can be compared simultaneously.

`submit-slacken.sh compare --help` gives basic help for the syntax of the compare command. The relevant code is in `com.jnpersson.slacken.analysis.MappingComparison`.

This job will do a per-taxon comparison and a per-read comparison. The per-taxon comparison calculates FP, FN, TP etc. Note that the rules here may not be exactly the same ones as the ones Bracken uses to determine whether a taxon is present.
The per-read comparison calculates FP, FN, TP etc. and also VP ("vague" positive) as well as an index value for each read (see Wright et al 2023) measuring how many steps above the true classification a read has been classified, if it is vague.
Overall metrics for each classification, including all of the above values, are output as a single line, so that the results of multiple compare jobs can easily be concatenated into a tsv file.

## Syncing output and running Bracken, post-Bracken comparison

The script `scripts/comparison/sync_output.sh` performs the following tasks: 

* Copy kreports and MappingComparison metrics from scratch to the local filesystem for long-term storage
* Run Bracken on the resulting kreports
* Compares Bracken outputs against the reference kreport using `scripts/comparison/compare_bracken_kraken` for each sample

Like the `compare` step above, this will generate one line of tab-separated data for each bracken output analysed. These outputs are then ready to be concatenated into a tsv file.

The script may need to be edited to configure some variables prior to the initial run.

Example:

`./sync_output.sh plant_associated rspc_gold_35_31_s7`

where plant_associated is the sample family, and rspc_gold_35_31_s7 is the classification group name.

## Concatenating output

`scripts/comparison/join_metrics.sh` will do this. For example, for pre-Bracken outputs (ending in *metrics.tsv):

`scripts/comparison/join_metrics.sh $(find plant_associated_v2 -name "*_metrics.tsv") > plant_metrics.tsv`

For post-bracken outputs (ending in *bmetrics.tsv):

`scripts/comparison/join_metrics.sh $(find plant_associated_v2 -name "*_bmetrics.tsv") > plant_bmetrics.tsv`



