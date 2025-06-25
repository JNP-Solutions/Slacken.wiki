For reference, this is the complete output of `slacken.sh --help`, current as of version 2.0.0

```
Slacken 2.0.0 (c) 2019-2025 Johan Nyström-Persson
Use <subcommand> --help to see help for a command. Use --detailed-help to see all options.
  -h, --help      Show help message
  -v, --version   Show version of this program

Subcommands:
  build
  classify
  classify2
  bracken-build
  stats
  inspect
  compare

```

### build

```
Build a new index from genomes with taxa.
      --detailed-help     Show additional help
  -i, --index  <arg>      Location where the minimizer-LCA index is stored
  -k, --k  <arg>          Length of each k-mer (default = 35)
  -l, --library  <arg>    Location of genome library (directory containing
                          library/)
  -m, --m  <arg>          Width of minimizers (default = 31)
  -s, --spaces  <arg>     Number of masked out nucleotides in minimizer (spaced
                          seed) (default = 7)
  -t, --taxonomy  <arg>   Path to taxonomy directory (nodes.dmp, merged.dmp and
                          names.dmp)
  -h, --help              Show help message

```

### classify

```
Classify genomic sequences.
  -c, --confidence  <arg>...   Confidence thresholds (a space-separated list
                               with values in [0, 1]) (default = List(0.0))
  -d, --detailed               Output results for individual reads, in addition
                               to reports
      --nodetailed
  -i, --index  <arg>           Location where the minimizer-LCA index is stored
      --min-hits  <arg>        Minimum hit groups (default = 2)
  -o, --output  <arg>          Output location
  -p, --paired                 Inputs are paired-end reads
  -s, --sample-regex  <arg>    Regular expression for extracting sample ID from
                               read header (e.g. "(.*)\."). Enables multi-sample
                               mode.
  -u, --unclassified           Output unclassified reads
      --nounclassified
  -h, --help                   Show help message

 trailing arguments:
  in-files (required)   Sequences to be classified (default = List())
```

### classify2

```
Two-step classification using a static and a dynamic index (built on the fly).
  -b, --bracken-length  <arg>    Read length for building bracken weights
      --classify-with-gold       Instead of detecting taxa, construct a dynamic
                                 library using the gold taxon set
  -c, --confidence  <arg>...     Confidence thresholds (a space-separated list
                                 with values in [0, 1]) (default = List(0.0))
  -d, --detailed                 Output results for individual reads, in
                                 addition to reports
      --nodetailed
      --detailed-help            Show additional help
  -g, --gold-set  <arg>          Location of gold standard reference taxon set
  -i, --index  <arg>             Location where the minimizer-LCA index is
                                 stored
      --index-reports            Generate reports on the dynamic index and the
                                 inputs' taxon support
      --init-confidence  <arg>   Confidence threshold for initial read
                                 classification (default = 0.15)
  -l, --library  <arg>           Genome library location for index construction
                                 (directory containing library/)
      --min-hits  <arg>          Minimum hit groups (default = 2)
  -o, --output  <arg>            Output location
  -p, --paired                   Inputs are paired-end reads
  -R, --reads  <arg>             Min initial read count classified (default =
                                 100)
  -s, --sample-regex  <arg>      Regular expression for extracting sample ID
                                 from read header (e.g. "(.*)\."). Enables
                                 multi-sample mode.
  -u, --unclassified             Output unclassified reads
      --nounclassified
  -h, --help                     Show help message

 trailing arguments:
  in-files (required)       Sequences to be classified (default = List())
  dyn-in-files (required)   Sequences to be classified
```

### bracken-build

```
Generate a weights file (kmer_distrib) for use with Bracken.
  -i, --index  <arg>      Location where the minimizer-LCA index is stored
  -l, --library  <arg>    Location of genome library (directory containing
                          library/)
  -r, --read-len  <arg>   Read length (default 100) (default = 100)
  -h, --help              Show help message
```

### stats

```
Get index statistics, optionally checking a genome library for coverage.
  -h, --histogram        Show taxonomic depth histograms for minimizers and taxa
  -i, --index  <arg>     Location where the minimizer-LCA index is stored
  -l, --library  <arg>   Location of genome library (directory containing
                         library/) for coverage check
      --help             Show help message

```

### inspect

```
Generate an index contents report.
  -i, --index  <arg>     Location where the minimizer-LCA index is stored
      --labels  <arg>    Labels file to check for missing nodes
  -l, --library  <arg>   Location of genome library (directory containing
                         library/)
  -o, --output  <arg>    Output location
  -h, --help             Show help message
```

### compare

```
Compare classifications against a reference mapping.
  -h, --header                 Reference mapping has a header line
      --noheader
  -i, --id-col  <arg>          Read ID column in reference (default = 2)
  -m, --multi-dirs  <arg>...   Directories of multi-sample mapping data to
                               compare
  -o, --output  <arg>          Output location
  -r, --reference  <arg>       Reference mapping for comparison (TSV format)
  -T, --taxon-col  <arg>       Taxon column in reference (default = 3)
  -t, --taxonomy  <arg>        Path to taxonomy directory (nodes.dmp, merged.dmp
                               and names.dmp)
      --test-files  <arg>...   Mapping files to compare
      --help                   Show help message
```
