**NOTICE!** This page is just a bunch of notes from internet. Not my own writings.

## AWS Kinesis at First Glance
* Kinesis can capture data streams at massive scale.
* Low latency
* Infinitely scalable
* We can have shards, a shard is a unit of capacity. 1000 transaction per second for each shard (1MB/sec)
* Takes complexities of distributed computing away like:
  - fault tolerance
  - monitoring
  - auto scaling

## Kinesis vs SQS
Amazon Kinesis is differentiated from Amazon’s Simple Queue Service (SQS) in that Kinesis is used to enable real-time processing of streaming big data. SQS, on the other hand, is used as a message queue to store messages transmitted between distributed application components.

## Kinesis Streams vs Kinesis Firehose
- Firehose is fully managed (scales automatically) whereas Streams is manually managed
- Firehose can only go to S3, Redshift, and ElasticSearch whereas Streams can go other services
- Kinesis Streams on the other hand can store the data for up to 7 days
- You may use Kinesis Streams if you want to do some custom processing with streaming data. With Firehose you are simply ingesting it to S3, Redshift or ElasticSearch
	- while delivering data with firehose, you can execute lambda to transform records and convert format (like json to Apache Parquet)

Kinesis Streams will not dynamically scale in response to increased demand, so you must provision enough streams ahead of time to meet the anticipated demand of both your data producers and data consumers.

## Kinesis Firehose Example
* Optional record transformation
* Optional record format conversion
* 4 options of destionation:
  -s3
  - redshift 
  - elasticsearch
  - splunk
* Optional prefix for s3 target (Firehose automatically appends YYYY/MM/DD/HH/ prefix (UTC) to delivered s3 files. You can also specify extra prefix and add '/' at the end to have it appear as a folder)
* Firehose buffers incoming records before delivering them to s3 (based on size or time interval)
* Compression and encrypyion option
