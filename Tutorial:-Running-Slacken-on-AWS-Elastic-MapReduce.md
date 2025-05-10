This tutorial will guide you through how do classify NGS samples using Slacken on AWS Elastic MapReduce (EMR). 

(This page is still under construction.)

EMR provides scalable clusters that can run many kinds of big data analytics, among them Spark jobs. For the user, the benefit of running on AWS EMR is that we can deploy large clusters. A large number of machines can operate in parallel, being billed per CPU-second. A cluster with 256 CPUs running for 1 hour will cost as much as a cluster with 512 CPUs running for 30 minutes. Large workloads can thus be completed quickly.

Please note that most of the steps described here will incur some kind of cost. We are not affiliated with Amazon and do not receive money when you use their services or follow the steps described in this tutorial.

This tutorial is written from the point of view of users who know Kraken 2 but are unfamiliar with Spark and EMR.
We will assume familiarity with the basic concepts of Kraken 2 sample classification. It is also helpful to run Slacken locally on a standalone machine before attempting to run it in the cloud. Although we assume little experience with AWS, basic experience using EC2 and S3 would be helpful.

## Prerequisites

Create an account on Amazon Web Services. [This link](https://aws.amazon.com/free/free-tier/) leads to the free account signup. For some of the steps described here, it may be necessary to add payment details and to expand your quotas beyond what the free tier allows.

For this tutorial, we will need the following parts of AWS:

* EC2, which runs virtual machines where the actual computation will be happening.
* S3, which is a cloud data storage platform. Data stored in S3 persists even when EC2 instances are shut down. This is where we will store the input data: the taxonomic index and NGS samples, as well as the output data: classified reads and taxonomic reports.
* EMR (Elastic MapReduce), which runs big data analytics on clusters. EMR will automatically configure and create clusters consisting of EC2 VMs, to which we can submit Spark jobs such as Slacken. The clusters will only exist for the duration of our jobs.

The following guide describes how to get started with AWS EMR: https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html

## Quotas

For this tutorial, we will be classifying samples on a cluster with 4 worker machines having 16 CPUs each. In addition, we will need one master machine, which will also have 16 CPUs. Thus the total CPU quota we will need will be 80 CPUs.



## Database and samples

For Slacken to run efficiently, the database and the sample should live in the same region, to avoid slow network traffic between regions.

Create an S3 bucket in the region where you want to run your cluster. We are storing the public databases in us-east-1, so if you intend to use those, us-east-1 would be our recommended region. However, charges vary by region. If you use a different region, you have the option to copy our database to that region before running the job.

Copy database using CLI

Samples must be uncompressed fastq files (extension .fastq or .fq). Compression, such as .gz or .bz2, is currently not supported. 

Upload using GUI

Upload using CLI

## Creating a cluster

OS and CPU

Machine types 

Permissions

If the cluster doesn't start 

## Adding the step

Spark job with arguments

## Running the step

Viewing the output

Monitoring the cluster

If the step fails

## Submitting steps from the CLI with slacken-aws.sh