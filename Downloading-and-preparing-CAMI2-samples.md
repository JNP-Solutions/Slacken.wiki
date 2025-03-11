Relevant scripts are in [/scripts/cami2](../../tree/master/scripts/cami2).

### Downloading

The script `download_cami2.sh` should be used. Edit as necessary to get the desired samples and reference mappings.

For the script to work, it is necessary to install `seqkit` and have this tool in the path (for deinterleaving paired-end samples).
This will move the /1 and /2 ends of paired-end reads into separate files, which is necessary for Slacken.
The script will automatically upload the samples to s3.

### Reference kreport

The CAMISIM mapping can be converted into a kreport.txt file, which can be used as a reference.

The script `c2kreport.sh` runs a local spark job for this procedure. Edit the file as necessary to set the path to Spark.

The relevant code is in `com.jnpersson.slacken.analysis.CAMIToKrakenReport`.

Example, with filtering on Species level (path/to/taxonomy must be a directory containing an NCBI style taxonomy):
```
for ((i = 0; i < 10; i++))                                  
do                
cat sample${i}_mapping.tsv | c2kreport.sh path/to/taxonomy Species output/sample${i}
done
```

### Generating a "gold set" of taxa 

Gold sets are generated for each sample by download_cami2.sh. They may be combined in the following way:

`cat gold_set_*.tsv| sort | uniq > gold_set_all.txt`



### Filtering

CAMI2 samples can be filtered to remove the ones that have no reference mapping at a given taxonomy level, e.g. Species. It is not necessary to also filter the reference mapping - it is allowed to be a superset.

When c2kreport.sh is run, as above, it will also generate a file ending in `ids_filtered.txt` with a list of read IDs that passed the filter. Using this, the filtering may be done using `seqkit`:

`seqkit grep -f sample0.ids_filtered.txt anonymous_reads.part_001.fq > anonymous_reads.part_001.f.fq`


