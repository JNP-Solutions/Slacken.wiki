This tutorial will guide you through how do classify NGS samples using Slacken on AWS Elastic MapReduce (EMR). 

EMR provides scalable clusters that can run many kinds of big data analytics, among them Spark jobs. For the user, the benefit of running on AWS EMR is that we can deploy large clusters. A large number of machines can operate in parallel, being billed per CPU-second. A cluster with 256 CPUs running for 1 hour will cost as much as a cluster with 512 CPUs running for 30 minutes. Large workloads can thus be completed quickly.

Please note that most of the steps described here will incur some kind of cost. We are not affiliated with Amazon and do not receive money when you use their services or follow the steps described in this tutorial.

This tutorial is written from the point of view of users who know Kraken 2 but are unfamiliar with Spark and EMR.
We will assume familiarity with the basic concepts of Kraken 2 sample classification. It is also helpful to run Slacken locally on a standalone machine before attempting to run it in the cloud. We assume only very basic familiarity with AWS (basic experience using EC2 and S3 would be helpful).

## Prerequisites

Create an account on Amazon Web Services. [This link](https://aws.amazon.com/free/free-tier/) leads to the free account signup. For some of the steps described here, it may be necessary to add payment details and to expand your quotas beyond what the free tier allows.

We will be concerned with the following parts of AWS:

* EC2, which runs virtual machines,
* S3, which is a cloud data storage platform,
* EMR (Elastic MapReduce), which runs big data analytics on clusters. EMR will automatically configure and create clusters consisting of EC2 VMs, and these will read and write data both to/from their local disk (physically on the machines) as well as S3. 

The following guide describes how to get started with AWS EMR: https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html

## Quotas

## Storing samples in an S3 bucket

## Creating a cluster

## Adding the step

## Running the step

## Submitting steps from the CLI with slacken-aws.sh