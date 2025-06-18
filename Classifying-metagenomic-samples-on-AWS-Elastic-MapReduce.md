This tutorial will guide you through the classifying of next-generation sequencing (NGS) metagenomic samples using Slacken on AWS Elastic MapReduce (EMR). Slacken is a Spark-based tool that improves on the Kraken 2 algorithm.

This tutorial is written from the point of view of users who know Kraken 2 but new to Slacken, and who are unfamiliar with Spark and EMR. It is helpful to run Slacken locally on a standalone machine before attempting to run it in the cloud (please see the [Slacken README](../). Although we assume little experience with AWS, basic experience using EC2 and S3 would be helpful. More background on Slacken may be found in [the 2025 Slacken paper](https://academic.oup.com/nargab/article/7/2/lqaf076/8158581).


As inputs, we will supply one sample from the CAMI2 "strain madness" dataset (or, optionally, your own sample), as well as a Slacken index available in a public S3 bucket. The outputs will be read classifications and taxonomic profiles for the sample. We will use the standard index, which corresponds to the genomes in the Kraken 2 standard database.

EMR provides scalable clusters that can run many kinds of big data analytics, among them Spark jobs. For the user, the benefit of running on AWS EMR is that we can deploy large clusters. A large number of machines can operate in parallel, being billed per CPU-second. A cluster with 256 CPUs running for 1 hour will cost as much as a cluster with 512 CPUs running for 30 minutes. Large workloads can thus be completed quickly.

Please note that most of the steps described here will incur some kind of cost. We are not affiliated with Amazon and do not receive money when you use their services or follow the steps described in this tutorial.

## Prerequisites

Create an account on Amazon Web Services. [This link](https://aws.amazon.com/free/free-tier/) leads to the free account signup. For some of the steps described here, it may be necessary to add payment details and to expand your quotas beyond what the free tier allows.

For this tutorial, we will need the following parts of AWS:

* EC2, which runs virtual machines where the actual computation will be happening.
* S3, which is a cloud data storage platform. Data stored in S3 persists even when EC2 instances are shut down. This is where we will store the input data: the taxonomic index and NGS samples, as well as the output data: classified reads and taxonomic reports.
* EMR (Elastic MapReduce), which runs big data analytics on clusters. EMR will automatically configure and create clusters consisting of EC2 VMs, to which we can submit Spark jobs such as Slacken. The clusters will only exist for the duration of our jobs.

The following guide describes how to get started with AWS EMR: [What is EMR?](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)

### Quotas

Most AWS services have some kind of per-user quota associated to limit resource consumption. This is helpful as a safeguard against unexpected costs, as for example a 10,000 CPU cluster created by mistake would cost a lot of money per hour to run.

For this tutorial, we will be classifying samples on a cluster with 4 worker machines having 16 CPUs each. In addition, we will need one master machine, which will also have 16 CPUs. Thus the total CPU quota we will need will be 80 CPUs.
We recommend m7g and m6g machines, specifically m7gd.4xlarge and m6gd.4xlarge, which have about 900 GB of NVMe storage, 16 CPUs, and 64 GB of RAM.

An overview of your quotas can be seen in the part of the AWS console called **Service quotas**.

The following quotas (under the Elastic Compute Cloud (EC2) section) may need to be increased:

* **[Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances]** to 80
* **All Standard (A, C, D, H, I, M, R, T, Z) Spot Instance Requests** to 80

Increasing these quotas for both spot and on-demand instances gives us more flexibility to configure the EMR cluster using any mix of the two types.

If these are less than 80, submit a request to increase them. The quotas are separate for each region, so make sure to request quota for the region you intend to run the cluster in (if in doubt, we recommend us-east-1 for this tutorial since the databases are hosted there).

Depending on your AWS account, you may also discover as you go along that additional quotas need to be increased. This is a one-time setup process that will need to be done the first time you run an EMR cluster.

For more info see the AWS guide [What is service quotas?](https://docs.aws.amazon.com/servicequotas/latest/userguide/intro.html).

### Creating an S3 bucket

We will need a location for storing the classified outputs. If you do not already have a bucket in the region where the cluster will be run, create a bucket there. For more details, see the AWS guide [What is AWS S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

If you wish to classify your own NGS sample, also upload it to this bucket.
The Slacken public S3 bucket also contains some CAMI2 samples that you can use, if you do prefer not to provide your own.

Samples must be uncompressed fastq files (extension .fastq or .fq). Compression, such as .gz or .bz2, is currently not supported.

## Costs 

EMR clusters are billed per second, although the price is quoted per hour per instance. Thus, if we are running a 5-machine cluster for 1h, you would be billed for 5h. If you run it for 6 minutes, you would be billed for 0.1h x 5 = 0.5 h, and so on. To reduce costs, it is important to turn off the cluster when it is not used. By default the clusters will turn off after 1h of inactivity, so you can reduce costs by turning it off immediately after you finish using it. (However, sometimes they take a while to create, especially with spot instances or when there is high demand, so if you are running multiple jobs in a short interval of time it may be easier to leave the cluster on.)

There is also a small surcharge for running EMR itself, and costs are different between different regions. In general, we always recommend experimenting with small jobs initially and gaining confidence about how the costs behave, by checking **Billing and cost management**, before scaling up to a large job. See: [What is AWS Billing and Cost Management?](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html). It our experience, can take up to a day for costs to show up in the billing console.

As of May 2025, the on-demand price for m7gd.4xlarge in us-east-1 was $0.85/h, which would mean a cost of 5 x 0.85 = $4.25/h for a cluster with 4+1 machines (4 workers and 1 primary). 

## Choosing the cluster size

For Slacken, the most important factor when deciding the number of machines in the cluster is the total amount of temporary disk space on the nodes. For example, each m7gd.4xlarge instance has 900 GB of space, so 4 worker instances give slightly less than 4 TB of total space.

The amount of space required is a factor of the index size (rspc is larger than standard), the size and number of samples being analysed (during multi-sample classification), and the task being run. Index building, Bracken weights and 2-step classification require more space than 1-step classification. If in doubt, we recommend roughly 4 TB as a starting point for the standard index, and 16 TB (16 worker instances in this example) as a starting point for the rspc index.

## Creating a cluster

In the **EMR** section of the AWS Console, go to **Clusters** and click **Create cluster**. We will now configure a cluster for the Slacken job. After the cluster has been configured once, the same configuration can easily be reused in the future.

Before filling out any other fields, make sure you select the region you want to create your cluster in (in the upper right corner).

### Name and applications

**Name**: Slacken cluster

**EMR release**: We have tested with EMR 7.8.0. Later versions may also work.

**Application bundle**: Spark interactive

Next you will get to tick a series of boxes to select the software to be included on the cluster. We need the following: **Amazon CloudWatchAgent** (for monitoring), **Hadoop**, and **Spark**. Everything else should be deselected.

**Operating system options**: Amazon Linux release

### Cluster configuration

Select **Uniform instance groups**.

**Primary** instance type: m7gd.4xlarge (if available in your region; otherwise we suggest m6gd.4xlarge or similar machine types as a replacement)

**Core** instance type: m7gd.4xlarge

As you make these selections, the UI will tell you the EC2 on-demand price and the current lowest spot price for your selected machine type. This is quoted per instance (machine) per hour, so multiplying the hourly price by 5 would give the total hourly price for the cluster in this case, where we plan to use one primary instance and 4 core instances.
 
**Task** instance type:

Click "Remove instance group" as we will not need it.

### Cluster scaling and provisioning

For our case we will use **Set cluster size manually** as this is simplest. Advanced users may wish to use the various auto-scaling options for clusters.

Set **Core** nodes to 4. This will give us 4 instances with 16 CPUs each.

If you select _use spot purchasing option_, then spot pricing will be used, which will give a lower price. However, spot nodes may be interrupted when demand is high, and the cluster may even fail to start. To keep things simple for this tutorial, we recommend not using the spot purchasing option until you are familiar with EMR.

### Networking

**Subnet** You must select one subnet (availability zone) in the region to launch the cluster in. Some availability zones may not have enough capacity for our selected machine type. If you get this message when launching the cluster, go back and try a different subnet.

### Cluster logs

**Publish cluster-specific logs to Amazon S3**: We suggest enabling this, as it makes it easier to debug problems when jobs fail. This will however store EMR logs in a separate bucket indefinitely, which incurs a small cost, even when the cluster is turned off. They can be deleted when no longer needed.

### Identity and Access Management (IAM) roles

**Amazon EMR service role**: Choose to create a new service role. Leave the default settings for the new role as they are.

**EC2 instance profile for EMR**: Create a new instance profile. Here we will provide a list of S3 buckets that the cluster will need access to. Add these buckets: `s3://slacken` (for public Slacken databases) and `s3://my-bucket`, where `s3://my-bucket` is your own preexisting bucket for storing input and output data. Do not add a trailing slash to the bucket names.

Now you are ready to click **create cluster**. If any error messages occur, go back and resolve them before trying again. If the cluster fails to be created, make sure it is fully terminated before trying to create it again, as you will otherwise run out of quota (it is helpful to wait a few minutes between clusters).

## Running a step

Now that we have a running cluster, we will add a step to classify reads from NGS samples.

While viewing the running cluster (still under the EMR section in the AWS console) go to the **Steps** tab. Click **Add step**.

**Step type**: Spark Application

**Deploy mode**: Cluster mode

**Name**: Slacken

**Application location**: 

```
s3://slacken/tool/Slacken-assembly-1.1.0.jar
```

**Spark-submit options**:

```
--class com.jnpersson.slacken.Slacken
```

**Arguments**:

```
taxonIndex s3://slacken/index/standard-224/idx_35_31_s7 classify -c 0.15 
-o s3://my-bucket/sample0 -p 
s3://slacken/sample/cami2/sample0/anonymous_reads.part_001.fq s3://slacken/sample/cami2/sample0/anonymous_reads.part_002.fq 
```

Of course, if you uploaded your own samples to an S3 bucket (as uncompressed fasta or fastq files), you can provide their location here.

Click Add Step.

### If the step fails

If the step fails for some reason, there will often be a short popup message in the EMR GUI that gives an indication as to what the error is. If the error isn't obvious, it's possible to view the **stdout** and **stderr** logs of the steps. Often, any important error messages will be in the latter. The easiest way to change some parameters and submit the step again after a failure is to clone it. Select the step (using the checkbox to the left of its name) and click the **Clone** button. You can now edit the settings and try to submit again.

### Viewing the output

To view the realtime output from the Slacken application, such as any status messages, click **stdout** next to the running step.

After the step has successfully completed, output will be created in an s3 bucket. Assuming that your output bucket was `s3://my-bucket`, these files will be: 

* `s3://my-bucket/sample0_c0.15_classified/all_kreport.txt` - the taxonomic classification overview report.
* `s3://my-bucket/sample0_c0.15_classified/sample=all` - compressed text files with the classification of each read.

These files can be downloaded using the S3 GUI or the AWS CLI (see below).

### Monitoring the cluster

While the cluster is running, it will consume various resources such as RAM and disk space on the nodes. These can be viewed on the cluster's **monitoring** tab. For large jobs, a lot of temporary disk space will sometimes be consumed. This can be viewed on **Inputs and Outputs**/**Capacity remaining (gigabytes)**, which is a total across all machines in the cluster. If any one worker node runs out of local disk space, the cluster may stall completely, and the easiest way to get back on track will be to stop the cluster and start again with more machines. Such a situation may also be identified by watching **Node status**/**MR unhealthy nodes**, which should normally be 0.

For a more detailed view of what Spark is doing, it is also possible to view the Spark UI in realtime while Slacken is running. This is available on the **Applications** tab of the EMR console. Under **Live Application UIs**, select **Spark History Server** to open that in a new browser tab.

### Terminating the cluster

After the step has finished, you may want to run other steps on the same cluster. When finished, don't forget to click the **Terminate** button in the upper right corner to shut the cluster down. Output files stored in S3 will persist even after the cluster has been deleted.

If you forget to terminate the cluster, it will by default be automatically terminated one hour after the last step in the queue has finished.

## 2-step classification and other variations

You can run any type of Slacken task on EMR, such as multi-sample classification, 2-step classification, index building, and bracken weights. For more details please refer to the Slacken [README](../). The arguments supplied to Slacken on AWS EMR are exactly the same as the ones you would use locally, except that file paths will typically refer to S3 instead.

For example, Slacken supports 2-step classification, an improvement on the original Kraken 2 method. To run 2-step classification, follow the instructions in [Running a step](#running-a-step) above, but change the arguments to the following:

```
taxonIndex s3://slacken/index/standard-224/idx_35_31_s7 classify -c 0.15 
-o s3://my-bucket/sample0 -p --
dynamic --reads 100 --bracken-length 150 --library s3://slacken/index/standard-224
s3://slacken/sample/cami2/sample0/anonymous_reads.part_001.fq s3://slacken/sample/cami2/sample0/anonymous_reads.part_002.fq 
```

This performs 2-step classification with the following parameters: confidence threshold (c) 0.15, 2-step heuristic R100, bracken reads length 150.

This will take a little longer and will need more temporary space on the worker nodes than the regular classification above. It will also produce a kmer_distrib file ready for use with Bracken.

For more information on 2-step classification, please see [the 2025 Slacken paper](https://academic.oup.com/nargab/article/7/2/lqaf076/8158581).

## Submitting steps from the CLI with slacken-aws.sh

By using the AWS CLI (command-line interface) it is possible to create the cluster in the EMR browser UI, and then submit steps to it using your own local scripts. The CLI is available [here](https://aws.amazon.com/cli/). For some users this may be easier than running everything from the GUI, especially if you wish to run a lot of steps.

Once the AWS CLI is installed, follow the instructions in the [appropriate section of the Slacken README](../#running-on-aws-elastic-mapreduce-or-large-clusters).

