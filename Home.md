# **Implement Endpoint and IAM role for a Server**

Reasons Behind this Cloud Service Project
Recently I have learned some beginner AWS Lab but I found the AWS Endpoint lab. So I made  hand on experience on it. Kindly I faced some kind of trouble while making the Project. Even last year’s work through tutorials is not perfect because the Endpoint service is updated which means its GUI and guidance are different from last year. So, I made hand on project for the Endpoint service in case you want to catchup the AWS Cloud.

### **What is IAM role? **
When we use the AWS CLI, we need to configure our credential first so that we can connect to our profile and get access as the permission of that profile. If the profile can only read for Instance, we can only config reading command with AWS CLI. When we don’t want to use the credential and user profile. We can implement IAM role to a resource.

### **What is Endpoint?**
As you know, every infra have a sensitive database that doesn’t have internet access to the Internet. We required Internet access to use AWS service. In this case, we can reply on AWS Endpoint. This feature guarantee to use AWS resource associated with IAM role without Internet access.
In this Project 
We will cover VPC, EC2 Instance, Bastion Host, Security Group, Elastic IP address, IAM role and Endpoint.

Process Implementation
1.	Create VPC
2.	Create subnet and route table ( public and private )
3.	Create Internet Gateway
4.	Attach Internet Gateway to VPC
5.	Access to instance and copy the private key file 
6.	Associate elastic IP address
7.	Create and attach IAM role
8.	Configure VPC endpoint

### **1.	Architecture Design**
I have drawn this diagram in draw.io website. It is pretty simple and user familiar. In the diagram, within my account, I used my IAM user named “Achawlay” in the Singapore region. There are 3 Availability zone and we gonna need only two AZ for this scenario. One public subnet and one private subnet are created in each of the AZs. 
Here is what we gonna do, 
We are accessing the instance in public subnet, and we are going to access the private subnet from public instance. Assume that the private instance as a server that should not be access to the Internet but the server still require to use AWS services. This is why we gonna use VPC endpoint which will let you use aws services with Internet connectivity.
![image](https://github.com/user-attachments/assets/906f9c15-d6c8-4990-85b0-4245ad75de26)
For the first thing , we will build new cloud environment for our Lab. You can use any CIDR range.