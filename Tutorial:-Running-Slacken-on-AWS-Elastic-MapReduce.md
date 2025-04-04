This tutorial will guide you through how do classify NGS samples using Slacken on AWS Elastic MapReduce (EMR). 

EMR provides scalable clusters that can run many kinds of big data analytics, among them Spark jobs. For the user, the benefit of running on AWS EMR is that we can deploy large clusters. A large number of machines can operate in parallel, but we are only charged for the time when the cluster is running. A cluster with 256 CPUs running for 1 hour will cost as much as a cluster with 512 CPUs running for 30 minutes. Large workloads can thus be completed quickly.

This tutorial is written from the point of view of users who know Kraken 2 but are unfamiliar with Spark and EMR.
We will assume familiarity with the basic concepts of Kraken 2 sample classification. It is also helpful to run Slacken locally on a standalone machine before attempting to run it in the cloud. We assume only very basic familiarity with AWS (basic experience using EC2 and S3 would be helpful).

## Prerequisites

## Quotas

## Storing samples in an S3 bucket

## Creating a cluster

## Adding the step

## Running the step

## Submitting steps from the CLI with slacken-aws.sh