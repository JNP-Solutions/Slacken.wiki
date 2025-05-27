This page details the structure of the AWS Open Data dataset "Metagenomic Indexes for Slacken" available for public access on Amazon S3. A [tutorial](https://github.com/JNP-Solutions/Slacken/wiki/Classifying-metagenomic-samples-on-AWS-Elastic-MapReduce) on how to use this data on AWS EMR is available.

## Indexes

The Slacken indexes are based on genomes from [NCBI RefSeq](https://www.ncbi.nlm.nih.gov/refseq/), as with Kraken 2. Currently we provide indexes based on RefSeq version 224 (this number is indicated in the index names). We aim to update the indexes regularly as newer versions of RefSeq become available. Indexes are available in `s3://slacken/index`.

### Standard-224

Available at `s3://slacken/index/standard-224`. This index contains the same sequences as the standard Kraken 2 database, i.e.: **archaea, bacteria, human, plasmid, UniVec_core, viral**. 

### RefSeq Prefer Complete (RSPC) 224
Available at `s3://slacken/index/rspc-224`. This index contains all sequences from RefSeq (including all of Standard-224), except that when a complete genome is available for a taxon (or a chromosome/set of chromosomes), we do not include incomplete genomes for that taxon. This is to avoid contaminating well-studied taxa with low quality genomes, but still provide the ability to identify unusual taxa when complete genomes are not available. 

| Index | Contains                                                   | Date      | Genome Library Size (GB) | Index size (GB) | HTTPS URL | S3 URL | Minimizer Inspect | Genomes Inspect | MD5   |
|------------|------------------------------------------------------------|-----------|--------------------|------------------|-----------|---|---------|---------|-------|
| Standard-224      | Refseq archaea, bacteria, viral, plasmid, human<sup>1</sup>, UniVec_Core                                                | 19/05/2025  | 198                | 130              | [.tar.gz](https://s3.amazonaws.com/slacken/index/standard-224.tar.gz) | s3://slacken/index/standard-224 | [.txt](https://s3.amazonaws.com/slacken/index/standard-224/idx_35_31_s7_min_report.txt) | [.txt](https://s3.amazonaws.com/slacken/index/standard-224/idx_35_31_s7_genome_report.txt) | [.md5](https://s3.amazonaws.com/slacken/index/standard-224.tar.gz.md5) |
| rspc-224     | All Refseq taxa         | 19/05/2025  | 1800                | 1900             | N/A | s3://slacken/index/rspc-224 | [.txt](https://s3.amazonaws.com/slacken/index/rspc/idx_35_31_s7_min_report.txt)| [.txt](https://s3.amazonaws.com/slacken/index/rspc-224/idx_35_31_s7_genome_report.txt) | N/A |

1. The human genome in the Standard library is indexed without low complexity masking (no k2mask), as in Kraken 2. 

### Contents of each index

Each index directory contains the following:

* **idx_35_31_s7** - directory containing parquet files mapping minimizers to LCA taxa. This is the main database.
* **idx_35_31_s7_bracken** - directory containing any pre-built kmer_distrib files for use with Bracken (Bracken weights).
* **idx_35_31_s7_taxonomy** - directory containing the taxonomy that was used to build this index. Required while classifying sequences with Slacken.
* **idx_35_31_s7.properties** - properties file for the index. Required by Slacken.
* **idx_35_31_s7_genome_report.txt** - a report showing the number of genomes (taxa) contained in the index.
* **idx_35_31_s7_min_report.txt** - a report showing the number of minimizers (records) containing in the index.
* **library** - the genomes used to build this index. Also required for 2-step classification with Slacken, and to compute Bracken weights.
* **seqid2taxid.map** - the mapping from genomes to taxon IDs used to build this index. Also required for 2-step classification with Slacken, and to compute Bracken weights.

The name idx_35_31_s7 reflects the default parameters of Kraken 2: 31-minimizers of 35-mers, using a spaced seed mask with 7 gaps.

## Metagenomic samples for testing

We provide a small set of NGS metagenomic samples from the [CAMI2 project](https://www.nature.com/articles/s41592-022-01431-4) for testing. These are provided to aid technical evaluation of the indexes in this dataset. Unlike the samples described in our Slacken paper, these samples are not filtered at the species level.

The samples are available in `s3://slacken/sample/cami2/` and come from the "strain madness" sample family. Each sample contains two FASTQ files with paired-end reads, `anonymous_reads.part_001.fq` and `anonymous_reads.part_002.fq`.

## Slacken software

The Slacken application JAR is available in `s3://slacken/tools`, to simplify using this dataset on EMR. 
