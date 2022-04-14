Implementation Steps:

1. Set up an MSK cluster
* Open the Amazon MSK console at https://console.aws.amazon.com/msk/.
* Choose Create cluster.
* Specify a name for the cluster.
* Create the VPC, security groups for the required Kafka topic.

![image](https://user-images.githubusercontent.com/89430529/163352101-5c59fda3-7dd4-4775-8961-7c2e8d192dfa.png)

​

2. Set up an Amazon Elastic Container Registry (Amazon ECR).

* Create two Amazon ECR repositories.Use the Docker CLI to tag an existing local image, and then push the tagged image to Amazon ECR registry. 

​
![image](https://user-images.githubusercontent.com/89430529/163354031-6e6ecf21-b0d8-4fac-b43b-7ab04151a71d.png)


3.Build and upload application JAR files to Amazon ECR.

​4.Create an ECS cluster with a Fargate task and service definitions.

* Create the CloudFormation yaml template, where service definitions are also mentioned.
* Create an ECS Cluster in the Resources section  of yml template.
* Create a stack in CloudFormation.

![image](https://user-images.githubusercontent.com/89430529/163355027-b347c3ee-ca0f-4173-8d11-d930542b732a.png)



5)Run our live event streaming application.

* After CloudFormation stack is complete, it automatically deploys the applications. The result is shown in  Amazon CloudWatch logs or by navigating to the Logs tab of the Fargate task.

![image](https://user-images.githubusercontent.com/89430529/163358949-3b938e52-ecab-4c7e-85e4-18cbc9927232.png)

![image](https://user-images.githubusercontent.com/89430529/163359084-4c2d5e6c-31c7-4dc2-88ee-1ffc5005f851.png)


![image](https://user-images.githubusercontent.com/89430529/163359146-98170649-b858-4cf5-a2e5-ad4c62381b2c.png)

![image](https://user-images.githubusercontent.com/89430529/163359198-0c12dda3-eb72-48ce-8dff-c8d16a0166ea.png)





​