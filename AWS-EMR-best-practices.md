### Machine types
The recommended machine families for most cases are m6gd and m7gd. For small workloads, c7gd and c6gd will suffice.

### Disk space
It is important to have enough free disk space on each machine for temporary data while Slacken is running. For example, each m7gd.4xlarge machine has 900 GB of physical SSD space. 4 machines would have a total of 3.6 TB.

When classifying samples, we recommend to allocate at least 10x the total uncompressed fastq size. For example, for 100 GB of input files, there should be at least 1 TB of temporary SSD space, plus some extra overhead. The Spark GUI can be used to monitor the amount of shuffle data being created. If any one machine runs out of disk space, the job will fail, and it's easiest to recover by stopping the whole cluster and start a new one.