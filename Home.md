Introduction to Project Kafka!

## **What is Kafka?**
Apache Kafka is a distributed data store optimized for ingesting and processing streaming data in real-time.

Kafka provides three main functions to its users:

1. Publish and subscribe to streams of records.
2. Effectively store streams of records in the order in which records were generated.
3. Process streams of records in real time.

Kafka is primarily used to build real-time streaming data pipelines and applications that adapt to the data streams. It combines messaging, storage, and stream processing to allow storage and analysis of both historical and real-time data.


Our project aims to implement Kafka for live event stream handling using twitter API. 

​
![image](https://user-images.githubusercontent.com/91152845/163332678-c26ba051-4993-4d09-8adc-70e9e221fce7.png)


Our streaming application architecture consists of a stream producer, which connects to the Twitter Stream API, reads tweets, and publishes them to Amazon MSK. A Kafka Streams processor consumes these messages, performs window aggregation, pushes to topic result, and prints out to logs.

To get started you have to complete this initial steps -

* Create an AWS account. Configure the required AWS resources in the us-east-1 or us-west-2 Region. ​
* ​Create an AWS Identity and Access Management (IAM) user.
* Create a Twitter developer account and get a Bearer Token and Access Token associated from the Twitter app.
![image](https://user-images.githubusercontent.com/91152845/163333936-f9420569-b7f3-428d-8e15-bbf7b4aff452.png)
 * Install Docker on local machine. Create a new repository on docker.

To implement this solution, we completed the following steps:

* Set up an MSK cluster
* Set up an Amazon Elastic Container Registry (Amazon ECR).
* Build and upload application JAR files to Amazon ECR.
* Create an ECS cluster with a Fargate task and service definitions.
* Run our live event streaming application.

​


​

​




