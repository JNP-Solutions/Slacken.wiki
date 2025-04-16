For reference, this is the complete output of `slacken.sh --help`, current as of version 1.1.0.

```
Slacken 1.1.0 (c) 2019-2025 Johan Nyström-Persson
Usage:
  -k, --k  <arg>            Length of each k-mer (default 35)
  -m, --m  <arg>            Width of minimizers (default 31)
      --maxlen  <arg>       Maximum length of a single sequence/read (default
                            100000000)
  -p, --partitions  <arg>   Number of shuffle partitions/parquet buckets for
                            indexes (default 200)
  -s, --spaces  <arg>       Number of masked out nucleotides in minimizer
                            (spaced seed, default 7)
  -t, --taxonomy  <arg>     Path to taxonomy directory (nodes.dmp, merged.dmp
                            and names.dmp)
  -h, --help                Show help message
  -v, --version             Show version of this program

Subcommand: taxonIndex
Build and use taxonomic minimizer-LCA indexes for classifying sequences.
  -h, --help   Show help message

 trailing arguments:
  location (required)   Path to location where index is stored

Subcommand: taxonIndex build
Build a new index from genomes with taxa.
  -l, --library  <arg>   Location of sequence files (directory containing
                         library/)
  -h, --help             Show help message

Subcommand: taxonIndex classify
Classify genomic sequences.
  -c, --confidence  <arg>...   Confidence thresholds (default 0.0, should be a
                               space separated list with values in [0, 1])
  -d, --detailed               Output detailed results for individual reads
      --nodetailed
  -m, --minHits  <arg>         Minimum hit groups (default 2)
  -o, --output  <arg>          Output location
  -p, --paired                 Inputs are paired-end reads
  -s, --sample-regex  <arg>    Regular expression for extracting sample ID from
                               read header (e.g. "@(.*):")
  -u, --unclassified           Output unclassified reads
      --nounclassified
  -h, --help                   Show help message

 trailing arguments:
  in-files (required)   Sequences to be classified

Subcommand: taxonIndex classify dynamic
Two-step classification using a static and a dynamic index (built on the fly).
  -b, --bracken-length  <arg>     Read length for building bracken weights
      --classify-with-gold        Instead of detecting taxa, construct a dynamic
                                  library using the gold taxon set
  -g, --gold-set  <arg>           Location of gold standard reference taxon set
  -i, --index-reports             Create reports on the dynamic index and the
                                  inputs' taxon support
  -l, --library  <arg>            Genome library location for index construction
                                  (directory containing library/)
  -C, --min-count  <arg>          Minimizer count for taxon inclusion in dynamic
                                  index
  -D, --min-distinct  <arg>       Minimizer distinct count for taxon inclusion
                                  in dynamic index
  -p, --promote-gold-set  <arg>   Attempt to promote taxa with no minimizers
                                  from the gold set to this rank (at the
                                  highest) Choices: root, superkingdom, kingdom,
                                  phylum, class, order, family, genus, species
  -r, --rank  <arg>               Granularity for index construction (default
                                  species) Choices: root, superkingdom, kingdom,
                                  phylum, class, order, family, genus, species
  -c, --read-confidence  <arg>    Confidence threshold for initial read
                                  classification (default 0.15)
  -R, --reads  <arg>              Min initial read count classified for taxon
                                  inclusion in dynamic index (default 100)
  -h, --help                      Show help message

 trailing arguments:
  dyn-in-files (required)   Sequences to be classified

Subcommand: taxonIndex brackenWeights
Generate a weights file (kmer_distrib) for use with Bracken.
  -l, --library  <arg>    Location of sequence files (directory containing
                          library/)
  -r, --read-len  <arg>   Read length (default 100)
  -h, --help              Show help message

Subcommand: taxonIndex stats
Get index statistics, optionally checking a genome library for coverage.
  -l, --library  <arg>   Location of sequence files (directory containing
                         library/) for coverage check
  -h, --help             Show help message

Subcommand: taxonIndex histogram
Get index statistics as histograms (minimizers by taxonomic depth, and taxa by taxonomic depth).
  -h, --help   Show help message

Subcommand: taxonIndex report
Generate an index contents report (inspect the index).
      --labels  <arg>    Labels file to check for missing nodes
  -l, --library  <arg>   Location of sequence files (directory containing
                         library/)
  -o, --output  <arg>    Output location
  -h, --help             Show help message

Subcommand: compare
Compare classifications against a reference mapping.
  -h, --header                 Reference mapping has a header line
      --noheader
  -i, --id-col  <arg>          Read ID column in reference
  -m, --multi-dirs  <arg>...   Directories of multi-sample mapping data to
                               compare
  -o, --output  <arg>          Output location
  -r, --reference  <arg>       Reference mapping for comparison (TSV format)
  -T, --taxon-col  <arg>       Taxon column in reference
  -t, --test-files  <arg>...   Mapping files to compare
      --help                   Show help message

```