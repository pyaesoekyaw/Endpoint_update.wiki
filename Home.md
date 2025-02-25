# **Implement Endpoint and IAM role for a Server**

Reasons Behind this Cloud Service Project
Recently I have learned some beginner AWS Lab but I found the AWS Endpoint lab. So I made  hand on experience on it. Kindly I faced some kind of trouble while making the Project. Even last year’s work through tutorials is not perfect because the Endpoint service is updated which means its GUI and guidance are different from last year. So, I made hand on project for the Endpoint service in case you want to catchup the AWS Cloud.

### **What is IAM role?**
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
We are accessing the instance in public subnet, and we are going to access the private subnet from public instance. Assume that the private instance as a server that should not be access to the Internet but the server still require to use AWS services. This is why we gonna use VPC endpoint which will let you use aws services without Internet connectivity.

![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/diagram.png)

### 2.Networking Layer
For the first thing , we will build new cloud environment for our Lab. You can use any _**CIDR range**_.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/VP.png)

As you have seen in diagram, we gonna **_create two subnets_** and make sure both are connected to **_our VPC_**.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/two-subnet-create.png)

We need to create **_route tables_** which will directly navigate to the **_Internet Gateway_**. 
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/two%20route%20and%20set%20main%20route%20table.png)

After that we need to connect raw materials we just laterally created. Associated each **_subnet_** to their appropriate **_route table_**. Click on **_route tables_**, click your desire route and **_edit subnet associations_** and choose plus save the association.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/associate%20with%20subnets.png)
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/private%20subnet%20associated.png)

I showed you one of the route table and subnet association. You’re going to configure the public route table and subnet association. Create the Internet Gateway and **_attach to our VPC_**.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/attach%20to%20VPC.png)

**_Internet gateway_** ensure to access the Internet from public subnet. For that reason, we have to edit the routing table of **_both routes_**. Click on public route, edit and **_add route_** to Internet Gateway for any destination `0.0.0.0/0`. Click on private route, edit and **_add route_** to Internet Gateway for any destination `0.0.0.0/0`. Because We are going to need Internet access for downloading _**AWS CLI**_. You might think this is not what **_private subnet_** meant. We will cover this case after.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/add%20route%20to%20IGW.png)
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/add%20route%20to%20IGW%202.png)

After we configure to connect with Internet gateway , every subnet associated with both route tables are able to access to the Internet. Then set the public route as a main route table for our VPC. Under **_Actions_**, click on **_set main route table_**.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/Set%20main%20route%20table.png)

After we set the route table, you can delete default route table which generate automatically.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/delete%20default%20route%20table.png)

Your **_resource map_** of the VPC look like mine, right? Both routes are associated with IGW.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/resource%20map.png)

### 3.Compute Layer
We will make one instance(ubuntu) inside public subnet. Following diagram show the _**network settings**_ configuration. _**Public IP**_ is crucial because we are going to access from our laptop. 
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/network%20setting%20of%20Instance%20create.png)

The following diagram illustrates the _**Network settings**_ of the database (instance of private subnet). We don’t need public IP because we are going to access with our cloud environment, not our laptop directly.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/network%20setting%20of%20database%20Instance%20create.png)

For the public instance, make sure you enable **_SSH Inbound Rule_** to the instance's **_Security groups_** from any network. For the database's **_Security group_**, make sure enable **_SSH Inbound Rule_** from only _**public instance’s private IP address**_. After accessing the Ubuntu (instance), copy the _private key_ file manually to the instance.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/copy%20pem%20key%20and.png)

### 4.Accessing Pubic Instance 
In ubuntu, we use `“vi”` to create and edit the document (private key file). Paste the key inside the file and save it.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/vi%20singapore%20key%20pem.png)

At first, you might think we can access with private key and already configured group policy of database. 
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/ssh%20to%20database.png)

Guess what , No! It ain’t like the way it is. We need to give _**permission**_ on the document. The command gonna be “`chmod 400 singapore_key.pem`”. And then we can establish a SSH connection to the database.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/permission%20denied%20pem%20key.png)

### 5.Setup Elastic IP on database instance
**_Even our instance’s subnet connected to Internet Gateway, we couldn’t reach to the Internet without public IP address_**. Initially , we are going to attached _**Elastic IP address**_ with the instance so that we can detach the IP after _**AWS CLI**_ downloaded. **_Create Elastic IP_** and **_attach_** the instance under **_Actions_** tab.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/associate%20EIP%20with%20instance%20-1.png)

Now we see the EIP we create earlier was attached as a **_public IP_** which means we can access the Internet and can also download the AWS CLI. The command would be “  `$ sudo snap install aws-cli –classic` ”. You can check with “ $ `aws –version`”.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/Elastic%20Ip%20confirm%20in%20database%20network%20page.png)

### 6.Configure IAM role 
AWS ClI requires account level authentication that consists of Secret key and Secret Access key. In order to avoid additional concern, we sometimes assign **_IAM role_** for the Instance so that the instance can access assigned permission on the AWS account without any credential.
Under the IAM dashboard, Click the **_IAM role_** and **_create a role_** with EC2 read permission.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/create%20iam%20role.png)

Click on **_Actions, Security_** and **_modify IAM role_**, **_update the IAM role_** which we create earlier.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/modify%20iam%20role.png)
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/update%20iam%20role.png)

Now, we can read EC2 instance information assigned by IAM role. Don’t forget this is done by EIP and Internet access. Without Internet access, we cannot manage aws resource.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/before%20EIP%20disassociate.png)

_**After detaching the Elastic IP, we are no longer access**_ to AWS resource. For this reason, endpoint take a role in this chapter. **_VPC Endpoint_** is a service which allows you to access only AWS services and resources without Internet access. 
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/after%20EIP%20disassociate.png)

### 7.Impletation of VPC Endpoint
Create the **_VPC Endpoint_** step by step like the following images.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/endpoint%20create.png)

We intend to use EC2 service.

![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/create%20endpoint-1.png)

Provide the service we desire to use for the project.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/services%20of%20end%20point.png)

Choose VPC and **_enable DNS name_**.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/services%20of%20end%20point-2.png)

Choose the subnet where our instance exits. You can create one or more instance to manage aws resource without Internet access.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/services%20of%20end%20point-3.png)

Choose desire security group and decide Policy for access permission.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/services%20of%20end%20point-4.png)

### 8.Troubleshooting DNS for VPC Endpoint
After that we couldn’t create VPC endpoint because our VPC **_doesn’t support DnsSupport and DnsHostnames_**.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/error%20of%20DNS%20support.png)

Choose your VPC and **_edit VPC settings_**.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/edit%20vpc%20setting.png)

Check both **_enable DNS resolution_ and _enable DNS hostnames_** so that you can create VPC endpoint.
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/enable%20dns%20hostnames%20and%20dns%20resolution.png)

Edit **_security group_** for incoming subnet range (private subnet range).
![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/edit%20inbound%20rule%20of%20endpoint.png)
Now we see that _accessing Internet_ is** denied** but _managing AWS resource_ is **allowed**.

![](https://github.com/pyaesoekyaw/Endpoint_update/blob/main/wiki_images/final%20destination.png)
