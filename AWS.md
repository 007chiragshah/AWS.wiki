## Traditional vs Cloud Computing

### Traditional
- Suppose we have to make one website and for that, we need to rent or buy one server then we need storage for that server so generally in earlier days 
  people are renting or buying a garage for storing the server and also we need to keep the space of that server very cold so need to place AC. 
- So the cost of infra becomes around 1 lakh and also need to hire one person who will maintain this server as our server need to run 24x7 so need to pay 
  that labor cost also if the sometimes hard disk is damaged or corrupted then need to change it then also need to keep the backup of that server 
  in another storage etc it will increase your maintenance cost and at one moment it will become higher than the infra cost.
- This is the cost before the development. Now you have developed your application launched it and while you are buying infra you thought there will 5k 
  users who will come and use this app but users only came near 1k so the cost which you have invested is west On the other hand, if users come more than 
  5k-6k like around 10k so this will increase the load on the server as it will more compare to server capacity in such case server will start performing 
  low or also got hung so in this you need to invest more as per your current load and it is also not guaranteed that this amount of users will stay 
  permanently so in such cases maintaining the load becomes very difficult.
- These are the limitation of traditional infrastructure.

### Cloud computing
- Now what if I say you do not need to buy any physical server, you can pay on use means if you stop using the server you don't need to pay, then if you have fewer users in starting you only take this much capacity server and if in future your users will increase you can increase the capacity of the server in minutes of time.
- You do not require any labor to maintain all the servers they will be managed automatically
- This is called cloud computing. As of now, 3 clouds are famous as per the level of the company:
  1. Google Cloud  - For the small level of companies using GCP
  2. AWS Cloud  - For the medium level companies using AWS cloud
  3. MS Azure - the large level of companies are using Azure cloud
- We can access these servers by using ssh from the terminal.
- In daily life, we are using cloud services like Gmail, and Drive, Watching series on Netflix, etc.
- Platforms like Hotstar on that they are not keeping large servers but when there is any interesting cricket or sports game coming the users are 
  increased so the server capacity automatically scaled up once users are decreased then the server capacity will automatically scale down as we have 
  seen this in Kubernetes and docker swarm.
- These are the benefits of cloud computing.

### Cloud computing service models
- There are mainly 3 types of services:
  1. IaaS  -- Infrastructure as a service
  2. PaaS  -- Platform as a service
  3. SaaS  -- Software as a service
 
 ![AWS_service_model](https://github.com/007chiragshah/AWS/assets/131476637/fc098424-fcd0-44f6-b3e4-25267d3dc842)

1. Infrastructure as a Service (IaaS)
   - IaaS provides access to fundamental resources such as physical machines, virtual machines, virtual storage, etc. IaaS provides the same technologies 
     and capabilities as a traditional data center without having to physically maintain or manage all of it. IaaS clients can still access their servers 
     and storage directly, but it is all outsourced through a “virtual data center” in the cloud.
   - This means you have full access to those servers and you can configure the OS that is running on them.
   - Examples: DigitalOcean, Linode, Rackspace, Amazon Web Services (AWS), Cisco Metacloud, Microsoft Azure, Google Compute Engine (GCE)

2. Software as a Service (SaaS)
   - The SaaS model, also known as cloud application services allows us to use software applications as a service. With SaaS, you don’t need to install 
     and run software applications on your computer (or any computer) or worry about configuring servers. Everything is available over the internet when 
     you log in to your account online. You can usually access the software from any device, anytime (as long as there is an internet connection).
   - Examples: Google Workspace (formerly GSuite), Dropbox, Salesforce, Cisco WebEx, Concur, GoToMeeting, Cloud-Based Microsoft Office 365, Slack, Canva, 
               HubSpot.

3. Platform as a Service (PaaS)
   - PaaS delivers a framework for developers that they can build upon and use to create customized applications. All servers, storage, middleware, 
     database tools, and networking can be managed by the enterprise or a third-party provider while the developers can maintain the management of the 
     applications.
   - PaaS services include application design, development, and hosting.
   - Examples: Microsoft Azure, Heroku, Google App Engine, Oracle Cloud Platform, IBM Cloud Foundry, AWS Lambda, etc.

***

## Deployment model of cloud
- Basically, there are 3 types of clouds:
  1. Public Cloud
  2. Private Cloud
  3. Hybrid Cloud

1. Public Cloud:
- We can access it over the cloud and we can access all the resources. 
- The cloud is publically available for all.

2. Private Cloud:
- Private cloud provides the service either over the Internet or a private internal network and only to select users instead of the general public.

3. Hybrid Cloud:
- It is the combination of Public and private clouds. So some companies have their own data center and also use the public cloud like AWS.

***

## AWS Pricing
- AWS has 3 pricing fundamental models:
  1. Compute - This means how much CPU and RAM we are using.   +
  2. Storage - This means how much HDD we are using for storage.   +
  3. Data Transfer (Download and upload from outside) - This means how much data we have transferred outside from the AWS network

- Take note that AWS will not charge if you are transferring files within the network.

***
## AWS Global Infrastructure
### Region
- We can get the details for the region from - https://aws.amazon.com/about-aws/global-infrastructure/
- Region will cover the availability zones. one region can have min 2 availability zones and max 6 availability zones.
- Regions are physically available and we can see from the map where regions are available and at which place regions will come soon.
- So one availability zones contains the multiple data-center and one region contains multiple availability zones.
- By default when AWS creates any region it will try to make 3 availability zone.

- We required regions at different places because of below reasons:
  - Data processing faster due to more regions. For example, if I am making a request from India and regions are not available in India then it will take 
    time compared to regions that are available in India.
  - Some governments are not allowed confidential data to be shared outside the country so they saved it within the country's region this is one of the 
    reasons too.
  - Disaster recovery. For example, if we are saving data in the Mumbai region and keeping one replica in another region so whenever something unexpected 
    happens in one region then our data will be safe in another region.
  - All the Regions are connected to each other through the ocean wire So the transfer speed is around 100mbps between the regions.
  - Every region has its own code like the Mumbai region has its code as 'ap-south-1'.
  - AWS has around 200 services but It's not necessary that each region has all the AWS services.

### Availability Zones
- one Availability zone contains multiple data centers and by default 1 region contains 3 availability zone, min 2 and max 6 availability zones.
- The distance between the two availability zone is around 100km.
- Now why we have created multiple availability zones and the simple word answer is that they are working as redundancy for each other if anything 
  unexpected happens at one zone then there are other 2 zones that will be available so our application will reachable.
- Each availability zone is connected to a different network, and a different power supply.
- Data transfer between these availability zones is very fast and in encrypted forms.
- Each availability zone has its own code.

### Local Zones
- AWS Local Zones are a type of infrastructure deployment that places compute, storage, database, and other select AWS services close to a large 
  population and industrial centers.
- As of Now we have discussed regions and availability zone, now for making this we need to select in which city we need to deploy or install our servers 
  in that case, local zones come into the picture.
- The reason local zones come into the picture is as it is providing single-digit latency means requested data will come within 10mSec.
- We can check the service availability in the local zone on the below link - 
  https://aws.amazon.com/about-aws/global-infrastructure/localzones/features/?nc=sn&loc=2
- So if you want single-digit latency then you need to choose the local zone which is nearest to you.

***
# EC2 Service

## EC2 Instance Creation in AWS
- This is the most important and widely used service.
- EC2 stands for Elastic Compute Cloud.
- With EC2 service we can create our Machine with the required resources.
- So to create any machine we can select the below things:
  1. Need to select the type of OS.
  2. Compute Power.
  3. How much RAM do we need.
  4. How much Storage do we need.
  5. We can select the uploading and downloading speed of the network.
  6. We can set the firewall rules on our machine like we can restrict some IPs.
  7. We can set the bootstrap script means whenever the machine is start that script will start getting executing.
  
- So to create the first EC2 instance follow the below steps:
  1. Create an account in AWS if you already have then login to AWS
  2. search the EC2 and click on that service.
  3. As of now no instance is running so click on the launch instance
  4. Then select the OS, Compute power, RAM, and Storage, create the key pair for secure login, and Keep the network setting and the security setting as 
     it is.
  5. Click on the launch instance and your instance will be created.

## Access of instance 

1. From Windows 10 or above versions
- Open CMD
- Go to the path where the private key is downloaded
- Run the command: ssh -i pvt_key host@hostIP
- By running this you will be login to that instance.
- Now you can run the below commands to verify that it is the same instance you've created.
  - cat /etc/os-release    -- To check the OS and its details
  - free -m      -- To check the memory
  - df -h      -- To check the storage of root
  - ip a       -- To check the private IP

2. From Windows which has a lower version than 10
- Open the app called GitBash
- Go to the path where key is stored.
- Perform the same steps as above from 3 to last.

3. Connect direct from AWS on the browser
- Simply go to the path EC2 > Instance > Instance_ID > Connect to Instance
- Then verify the username in the username field and click on the connect.
- It will launch the terminal on the browser and you can easily access it.

Important Note:  When we create the instance it will by default select the availability zone for example, for the Mumbai region default availability zone 
                 is ap-south-1b. So what to note is the default zone for each instance is different for my instance it is ap-south-1b and for someone 
                 else instance it will be ap-south-1a and might for others it will be ap-south-1c so this way AWS manages the default availability zones 
                 because if it is same for all then there will be more load on single zone compare to other two.

4. Connect from Linux
- Login to Linux instance.
- Go to the path where the private key is stored.
- Now give the permission as 'sudo chmod 400 key_name'
- Then run the command: sudo ssh -i key_name host_name@host_ip'

## Sample Application on EC2 instance
- Login to terminal of EC2 instance.
- login as a root with 'sudo -i'
- Run 'apt-get update'
- Run 'apt-get install nginx' to install the nginx
- Run 'nginx -t' to check nginx is installed or not
- Run 'curl localhost' -- it will display nginx webpage on terminal
- Run 'cd /var/www/html' -- To go to the path where html file is stored
- Run 'echo "welcome boys" >> index.html' to create html file with content "welcome boys
- Run 'curl localhost'  -- Now it will show "welcome boys" message

## User Data on EC2 - Bootstrap Script
- Launch the new instance.
- Select OS, Compute power as earlier we selected.
- In the network setting click on 'Allow HTTP traffic from the internet"
- Keep storage as it is
- Note: When we delete the instance it also deletes the root volume and this setting will be found in storage>Advance while creating the instance as 
  shown in the below image.
  ![storage_delete](https://github.com/007chiragshah/AWS/assets/131476637/a9f465a7-131b-45f3-969b-f831456236ed)

- Now while selecting all at last click on the 'advanced details' and in that at last you will find the user data and in that need to write small shell 
  script as below:
  
  ![user_data](https://github.com/007chiragshah/AWS/assets/131476637/d1a71c8c-4983-4135-8b14-a25ba0a15fb1)

- Then click on the launch instance.
- By default, this script will run with the root user.
- We can use all the app like Jenkins, terraform, ansible, AWs to deploy the application.

## AWS Security Group
- This is a firewall that is before your instance, and by using this we can restrict which traffic comes and go.
  
  ![AWS_Security_Groups](https://github.com/007chiragshah/AWS/assets/131476637/e931245e-9099-4d27-b5c8-6c44d3672563)

- So as you can see in the image the IPs and Ports which we have allowed only that IPs and Ports will be passed through the firewall and others will be 
  blocked and cannot go through the firewall.
- All this we can achieve with the security group and in the security group we can able to write the rules only for allowed IP, and not able to write the 
  rules for denying the IPs
- The rules which we write for incoming IP are known as inbound rules and outgoing IP will be known as outbound rules with respect to instance.
- We can assign multiple security groups to a single instance and same we can assign a single security group to multiple instances.
- We can add/remove security groups from an instance with the instance is in a running state means we do not require to stop the instance while 
  adding/removing the security groups.
- The best practice is to keep the security group for ssh and for our application ports to be different. So when the work of our instance is over so we 
  can remove the ssh security group so no one can attack or hack our instance.

## Instance Type in EC2
- while creating an instance we have to select the compute power by selecting the instance type.
- So by clicking on 'compare instance type' we can see how many instance types are available.
- Generally, the name is starting with 't1.micro', t2.nano', t2.micro', etc. so here is the explanation of the name below: 
   - t  -- it represents the type of instance
   - 1,2  -- It represents the version, like if in future new version comes then it will be as t3, t4 
   - nano, micro  --- It represents the size of the instance like cpu, ram, storage, etc. there are large, small, xlarge, 2xlarge
- Now how we can know when we have to use which type? 
- So click on this link - https://aws.amazon.com/ec2/instance-types/
  
  ![EC2 types](https://github.com/007chiragshah/AWS/assets/131476637/bc2dcb5b-fcf2-4236-9aaa-ec03d06f787c)

- As shown in the image the name itself defines its type.
- So based on our application type we can select the different types even if there are multiple versions in each. 

## AWS Pricing | Reserve Instance | Spot Instance | Saving Plan | Dedicated Host

### On-Demand Instance

- AWS is charging a high price for on-demand instances.
- For Windows and Linux OS it will charge for the first 1 minute even though you have used the instance only for less than 1 minute but it will charge 
  for a complete one minute and then after it will charge per second means if you have used an instance for 80sec it will charge you for 80sec.
- for other OS systems AWS will charge hourly based.
- Now when using an on-demand instance, we can use it when we have some work to do and then delete the instance then we can use the on-demand instance 
  and when we do not know how much load going to come means if we have developed one app and bought instances for 10 users and suddenly users increased 
  to 10000 then we have to you an on-demand instance.
- Hotstar is the best example of that
- With this instance, you are not in any type of commitment with AWS you can use whatever you want to use.

### Reserve Instance
- Amazon EC2 Reserved Instances (RI) provide a significant discount (up to 72%) compared to On-Demand pricing and provide a capacity reservation when 
  used in a specific Availability Zone
- When we have the idea that our application or website will work or run upto 3years minimum then we can purchase the 2-3 reserved servers and it will 
  benefit as it provides the discount. Suppose it gives a 50% discount then the cost we are giving 1 lakh in on-demand instance will become 5o,000 in 
  reserved-instance.
- Now as mentioned above amazon is giving upto 72% max discount but the percentage of discount will depend on the below things:
  1. Which OS, instance type, and in which region do we want to reserve the instance?
  2. For how much time want to reserve the instance, if we are reserving the instance it will give less discount but if we reserve the instance for 3 
     years then it will give more discount.
  3. Then how we are making payment means suppose we have reserved the instance for 3 years and if we are doing the whole payment in a single time then 
     it will give more discount and if we are taking more time to complete the whole payment the percentage of discount will decrease as time increases.
- There are 2 types available in reserve instance:
  1. Convertible - This means when we have reserved one instance for 3 years and after some time if we want to change the OS, Instance Type, Storage, 
                   etc. We can able to change but for this AWS will take charge of which is the difference between the old configuration and the new 
                   configuration. But for this type, AWS will not give the max discount of up to 72% as we have used one more feature of AWS.  
  
  2. Non Convertible - In this type once we have reserved the instance with the configuration then we are not able to change anything.

### Spot Instance
- This is the instance that is giving a discount of up to 90% compared to on-demand instances. 
- How do spot instances is working?
   - Let's take one example to understand the working of spot instance. So you go into one hotel which has 25 rooms but the 23 are full and only 2 rooms 
     remain. The cost of each room is 1k but you can't afford 1k for 1 room so you went to the manager and told him that you cannot able to afford 1k for 
     the room but you are able to give 100 for that room and the manager also know that he wants to full all the rooms and if he denies and if any other 
     customer will not come then he will also lose that 100rs so he will give you the room but with one condition that you can use that room until new 
     customer did not come who pays more than you if someone comes and he is paying more than you then you have left that room. So this way you got a 
     discount of 90% and also use all the facilities of that room.
   - So the same way to buy an AWS spot instance you have to bid for it and if your bid is high let's say $2 then you will get this spot instance and you 
     can use all the features of that instance but when the time someone else comes and will pay $2.5 for that same instance that instance will assign to 
     that user with some amount of time. But the time a new user is not coming you can able to use that instance with all the facilities.
- You can use Spot Instances for various stateless, fault-tolerant, or flexible applications such as big data, containerized workloads, CI/CD, web s 
  servers, high-performance computing (HPC), and test & development workloads. Because Spot Instances are tightly integrated with AWS services such as 
  Auto Scaling, EMR, ECS, CloudFormation, Data Pipeline, and AWS Batch, you can choose how to launch and maintain your applications running on Spot 
  Instances.
- So in simple words, Spot instance is providing a high discount with 0 reliability.

### Dedicated Host
- Dedicated Hosts can be purchased On-Demand (hourly) or can be purchased as part of Savings Plans.
- A Dedicated Host is a physical EC2 server fully dedicated for your use.
- Dedicated Hosts are recommended for:
   1. Users looking to save money on licensing costs
   2. Workloads that need to meet corporate compliance requirements
   3. Users looking to offload host maintenance onto AWS while controlling their maintenance event schedules to suit their business’s operational needs

### Saving Plan
- Savings Plans is a flexible pricing model that can help you reduce your bill by up to 72% compared to On-Demand prices, in exchange for a commitment to a consistent amount of usage (measured in $/hour) for a 1- or 3-year term.
- AWS offers three types of Savings Plans: 
  1. Compute Savings Plans, 
  2. EC2 Instance Savings Plans, and 
  3. Amazon SageMaker Savings Plans.

## Create Windows Instance In AWS
- So to create the first EC2 instance follow the below steps:
  1. Create an account in AWS if you already have then login to AWS
  2. search the EC2 and click on that service.
  3. Click on the launch instance
  4. Use any name of the instance.
  5. Select the Windows OS
  6. create the private key or you can use the existing private key.
  7. Then keep the network, security, and storage setting as it is or you can change it as per requirement.
  8. Click on the launch instance and your Windows instance will be ready.
  9. Now need to access the Windows instance then click on the connect > RDP Client > Download the RDP client
 10. Click on the 'Get Password' > Upload that private key > click on Decrypt password
 11. Password will be available.
 12. Once you open that app it will ask for the password, so you can enter that password that we have generated.
 13. then click on yes > yes and your Windows instance will be ready as shown in the below image.
    
![windows_instance](https://github.com/007chiragshah/AWS/assets/131476637/420e215f-21e7-4a99-a17c-477c030d960c)

- You can see the instance details on the wallpaper and the IP also you can check in CMD with 'ipconfig' command.

### Connect instance from Linux
- Download rimma application from Linux: sudo apt-get update; sudo apt-get install remmina
- Open the app and configure the IP, username, and password.

## Instance Metadata With UserData 
- The metadata of the instance is like AMI ID, instance ID, and storage. So how to access these details inside the instance?
- Launch one Linux instance and connect the instance.
- Run 'curl 169.254.169.254'    -- This IP is known as magic IP
- Once we run this it will list all the API groups.
- We will use the latest API group along with the above URL as - curl 169.254.169.254/latest
- It will list out which details you want so we will select meta-data along with the above URL as - 169.254.169.254/latest/meta-data/
- It will list out all the data and we need to select the data for which value we want, suppose we want to know what is ami id then we will select it and 
  write it along with the above URL as - 169.254.169.254/latest/meta-data/ami-id
- Kindly note that the '/' behind the output of the meta-data is a directory so we can go into that and select the info we want.
- We can use this while writing the user data at the time of launching the instance as below:
   #!/bin/bash
    ami-id=$(169.254.169.254/latest/meta-data/instance-id)
- In this way, we can use these details with user data.

##  Attach Elastic/Static IP to an EC2 Instance
- When we stop/start the instance the public IP address gets changed so to avoid that we can assign Static IP to the instance.
- So we can go into the elastic IP addresses > Allocate Elastic IP address
- Once the allocation is done you can give any name you want then select that IP > action > associate elastic IP > Select the instance and click on 
  associate.
- Note that while associating you can also give the private IP.
- We can use this when we have to create the website, or if we have one dedicated server, etc.

### Detach IP
- First, we have to check if that IP is associated with any instance or not and if it is associated then first we have to disassociate it then we can 
  release that IP from the same path we have created it.

## Elastic Block Storage (EBS)
- The concept of EBS is similar to Storage Area Network (SAN), in this we have multiple storage devices shared with multiple devices over the network.
- Like In Windows when we installed any OS it will be stored in the 'c' drive and in Linux it will be stored in the root '/'.  Now the question is can we 
  attach this storage via the storage area network? so the answer is yes we can.
- This is why when we create any storage in AWS we are selecting EBS volume like our root storage will be attached to the virtual storage device which is 
  called EBS in AWS.
- So when we attach root storage to a virtual storage device then our data will be accessed via the network so There will be a little bit of latency as d 
  data will be transferred over the network. 
- We can attach multiple EBS volumes to a single instance. If our instance got deleted even though we can store data in EBS this way our data won't be 
  lost.
- In simple words, EBS is a virtual HDD that we are connecting to our instance.
- Now the question is can we attach a single EBS volume to multiple instances? The answer is yes and No both because there will be 6 subtypes in EBS 
  volume so out of 6, 2 types (which is io1 & io2) of single EBS we can attach to multiple instances, and 4 types of single EBS we can attach to only 
  single instances.
- When we create the EBS volume it will be locked in the availability zone and we can attach this EBS volume to that instance only which was created in 
  that zone. This means if we created the EBS in ap-south-1A then we can attach this EBS to the instance which is created in ap-south-1A.
- Once the EBS volume is created then we can able to increase the storage of that EBS volume and also we can able to take this EBS volume from one 
  availability zone to others with the help of a snapshot (This we will learn later in this series).
- now another question is can we store the data at the same place where our instance is created so we do not need to transfer the data over the network 
  and avoid that little bit of latency? So the answer is yes we can do that but there is one issue if we do that and then if we stop/terminate the 
  instance our total data will be lost.
- So when we create the volume by default it will be back by 'EBS volume' but if we need that storage at the same place our instance is then we need to 
  select the storage type which is backed by 'Instance-Store'.

### EBS Volume creation
- We can create the volume by going to EBS > Volumes > Create volume
- While creating the volume we can select memory size and availability zone.
- Once the volume is created its status will be as available and once we attach this volume to any running instance it will be changed to in-use status.
- Now we check the same by connecting the instance > run command 'lsblk' then you can see your volume is got attached

### How to store data in that volume?
- To store any data we need to first mount the volume with any directory like we are inserting the pain drive and it will create one disk.
- first, create the directory and then format it to that directory as 'mkfs.formate_name volume_name' run the mount command as: mount disk_name 
  directory_name
- This way it will be mounted to that directory and then go into that directory and create some files and data.
- This way we can store the data but with the mount command the disk will mount temporarily so when we restart the instance it will unmount and will not 
  be mounted automatically.
- To do so we need to do an entry in the fstab file.

### Detach an EBS volume from one EC2 Instance and Attach it to Another One
- As we have discussed earlier same we will check if we detach the earlier volume from the current instance and will attach it to another one and will 
  check if the earlier create data is still there or not.
- create a new instance and attach this creates volume the same as attached above.
- Now take note that this time we do not have to format the disk so do not run the command else all the data will be lost instead of this run this 
  command to know the file system: 'file -s volume_name'
- Then create one directory to mount that volume and then mount the volume as we did above.
- Then go into that directory and check if earlier created data is there or not and the answer is yes the data will be there.

### Resize EBS Volume and Resize the File System
- While resizing the volume we can only able to increase the size, we cannot decrease it.
- So to resize the volume go into EBS > Volumes > Select the volume > modify volume > increase the size > save
- Then go into the instance and run the command 'lsblk' and check your volume is increased.
- But when you check with 'df -Th' it is still old size means block storage increased but the file system is not.
- So to increase the file system we need to run the command: 'resize2fs'
- Then check again it will increase to the new size.

### How to Resize ROOT EBS Volume
- Resize the root volume as above.
- Connect the instance and when you run the command it will give you output as 'Nothing to do'
- So for root volume first we need to run command: 'growpart root_dir_name'
- then run command: 'resize2fs root_dir_name
- In the case of xfs file format need to run command xfs_growpart

### Attach One EBS Volume to Multiple EC2 Instance
- There is 2 types of hypervisors are available in the AWS: 1. XEN Hypervisor, and 2. Nitrobased hypervisor
- XEN based hypervisor will not support multi attach volumes and when you do so you will get the error as shown in the below image.
  
  ![multi_attach_error](https://github.com/007chiragshah/AWS/assets/131476637/e80d3874-738a-40e6-abdf-16e4f553fd1d)

- We can check the supported instance type on the link - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html
- So we need to change the type of instance and note that we cannot change the instance type while instance is running so we need to stop the instance 
  and then we can change the instance type which is comes under nitro based hypervisor. We can change instance type one at a time
- For multi attach we need to create the volumes which has type either io1 or io2 because only in this 2 types we will get the option for 'enable multi 
  attach'.
- Then we can attach the multi creared volumes to multiple instance and once it done status will changed to 2 attached.

### Type of EBS Volumes - Which EBS Volume should I use ?
- While creating the volume we need to take care of the below things:
  1. IOPS (300/3000) - It means many i/p-o/p operations can be done per second.
  2. Throughput (MiB/sec) - It means how much of MB data can be transfer per second.
 
  ![volume_setting](https://github.com/007chiragshah/AWS/assets/131476637/388193aa-c590-45e2-858d-63cd3651d093)
- So there are some apps in which we need high speed of i/p-o/p transfer and for that we need to select io1 or io2 instance type.
- By default the instance type selected is General Purpose 2 (gp2).
- The size of IOPS in case of gp2 will be up and down based on storage size.
  
![EBS-Volume](https://github.com/007chiragshah/AWS/assets/131476637/07d99487-61d8-4d61-893e-4e815bc7951f)

- As you can see in the image highest IOPS we can achieve with the io1 and io2.
- Cold HDD (sc1) and throughout Optimized HDD (st1) are non-bootable EBS volumes so we cannot use these types for our root volume.
- We can get the reference of the EBS volumes from link - https://aws.amazon.com/ebs/

## Snapshot Overview - AWS Snapshot - EBS Snapshot
- Snapshot is used to take a backup and it will take backup in point of time means if we have used the snapshot at 20:00 then we have the backup till 
  20:00 and the data after 20:00 will come it will not be backuped with snapshot and for that we need to take snapshot again.
- One use case of this is we have one stable instance is running and now we want to do some experiment in that so if we didnot take any backup and while 
  experiment we mistakenly did the incorrect configuration then our data will be lost so before doing experiment will take a snapshot of that and then do 
  the experiment so if any mistake is happen we can get back to that point with the snapshot backup.
- Same case we can use in case of EBS, so we can take the snap of EBS volume so in case by mistakenly data got deleted we can restore it at some point 
  with the help of snapshot. We can set that snapshot will be automatically taken after some amount of time so we donot have to do it manually.
- As we have discussed earlier our EBS volume is zone spacific but the snapshot is the region specific.
- So suppose we have one volume at south-1A so we can take snapshot of that volume and then we can restore it in south-1B so this way we can transfer our 
  volumes from one availability zone to other availability zone under same region.

- Working of a snapshot:
  - As name EBS it is storing our data in blocks.
  - Snapshot is taking backup in incremental order, for example we have 100Gb of volume and 40Gb is full so we have taken the snapshot of that point so 
    our 40Gb will backuped, now after 2 days new 15Gb data came and again we are taking snapshot so it will check that we already have the snap of 40Gb 
    so it will take 15Gb snap only. This is also called differential incremental backup.
  - There are 3 types of backup:

      ![backup_difference](https://github.com/007chiragshah/AWS/assets/131476637/05a572aa-02f7-48d3-aec0-044679b5aa3d)

    1. Full backup         - All Data is being backuped every day, the backup speed is low and size required to store backup is large.
    2. Differencial backup - In this type suppose on sunday full backup is done then after it will backup the differencail data since full backup means 
                             moday it will backup only moday's data as it is different from sunday's full backup then Tue it will backup monday and 
                             tuesday data as both days data are differential from sunday backup and so on. Sometime it is also called "Cumulative 
                             Incremental backup".   
                           - In this type backup speed is high compare to Full backup but slower compare to incremental backup.
    3. Incremental backup  - In this type it is also also back up only the changed data, but it only backs up the data that has changed since the last
                             backup -- be it a full or incremental backup. They are sometimes called "differential incremental backups"
                           - Let's suppose that you do an incremental backup on Tuesday, you'll only back up the data that changed since the incremental 
                             backup on Monday. The result is a much smaller and faster backup.   
 
  - We can refer below difference to get more clarity on different backup policies.
    
    ![difference_table](https://github.com/007chiragshah/AWS/assets/131476637/afa55cf6-1b09-4018-895a-7cbefe5b3c4b) 

- By default snap is working on the incremental backup in AWS.
- Now one question is suppose we have done the full backup on Sunday and then after it will only backup the differential data so what if the full backup 
  got deleted then we cannot access those data in case of incremental backup how AWS manages this backup is it if you delete the full backup storage 
  so first it will move that back up to the next available backup so this way our data will not be lost.

### Create First Snapshot - EBS Backup
- Create the instance.
- Create one EBS volume and attach it to that instance.
- Mount that volume and then create some files in that volume.
- Then Go into the EBS volume > Select that Volume > Take a snapshot
- Then again create some files into that instance.
- Once it is done then go into the EBS > Snapshot
- Select that snapshot and create the volume, while creating the volume you cannot change its size but you can change its instance type.
- Then select the zone in which you want to allocate this volume.
- Then go into that instance and check the file system with 'file -s' command.
- Then mount that volume and check if there is data available till the snap is taken or not and the answer is yes the data after the snapshot is taken 
  are available but the data after the snap is not available.
- So to do so we need to take another snap and then we do not need to attach all the snaps but we can directly attach the second snap and it will 
  store the new as well as the data taken in the first snap will also store.
- By default, the snapshot is stored in S3.
- There is one feature in the snapshot is 'Manage Fast snapshot restore'. As we have discussed by default snap will be stored in the S3 and suppose you 
  have a snapshot size that is big then it will take time to restore from S3 to storage. So if we enable this feature then the AWS will make this process 
  faster by increasing the computing and memory power behind the scene.

### Automate EBS Volume Backup - EBS Lifecycle Manager
- Go into EBS > Lifecycle Manager
- Select the EBS snapshot policy
- Target the resource type - volume -- We can also take a snapshot of the instance
- select the tag which we have given while creating the volume
- Mention the appropriate description in the description field.
- select the IAM role (as of now keeping it default, will learn in deep in incoming videos)
- Keep policy status enabled and then click on next
- Now fill in the Schedule Details
- select the schedular name
- Frequency - like when to take backup daily,weekly, Monthly, yearly or custom
- select the starting hours
- Then in Retention, we can select the count or Age of how many snaps we have to keep before new snap
- Click on review policy and create policy

### Snapshot and AMI Recycle Bin
- As of now when we delete the snapshot it will be directly get deleted.
- But we can create the rule in recycle bin so when we delete the snap it will go into the recycle bin and we can keep the days like for how many days we 
  need to keep that deleted files in recycle bin so if any things got deleted by mistake we can easily recover it from recycle bin.

### Copy Snapshot From One Region to Another
- When the snapshot is created there is one option coming is 'copy snapshot'.
- So click on 'copy snapshot'  and then select the region where you want to copy.
- While creating the copy you can enable that to encrypt the snapshot and then click on copy.
- Take note that when you copy the encrypted snap the volume created by that snap is also encrypted.

### Encrypt the EBS Volume - What will happen when we encrypt the EBS volume
- Encrypted Volume:
  - When we create the encrypted volume it will ask for the KBS key by using it our volume will be encrypted. so we can choose the default key or else we 
    can specify the customer KBS key to encrypt the volume.
  - We can verify from the encryption tag and for unencrypted volution status of encryption will be 'Encrypted'. 
  - When we create the snapshot of the encrypted volume by default encryption will show as encrypted and the key is the same and the snapshot will also 
    be created as encrypted.
  - Volumes that are created from encrypted snapshots are automatically encrypted using the same key as the snapshot, or using a different key that you 
    specify.
  - We can change the setting that whenever any volume is created it will be by default encrypted and we can do that by going into Ec2 Dashboard > 
    Setting > EBS encryption > Manage > check in the checkbox of Enable > Update EBS encryption
  - The data on the server will be shown in the decrypted form and the decryption and encryption on the AWS is done with very low latency

- Unencrypted Volume:
  - While creating the unencrypted volume we do not have to use any key, we simply just create the volume.
  - We can verify from the encryption tag and for unencrypted volution status of encryption will be 'Not Encrypted'.
  - When we create the snapshot of the unencrypted volume by default encryption will show as encrypted and the snapshot will also be created as 
    encrypted.
  - Volumes that are created from unencrypted snapshots are automatically unencrypted, but you can choose to encrypt them using a specific key. If no 
    snapshot is selected, you can choose to encrypt the volume and specify your own key.

## AWS AMI - Amazon Machine Image - Create your Own AMI
- As of now we have created the Ubuntu AMI and Windows AMI but after that, we need to install the things which we want, suppose we want that when we 
  install the image we want nginx will be installed on that and our application should be working on that.
- For that, we have to create our own AMI first we create an instance and then we will install the nginx and our application then from that instance we 
  will create the image so whenever we will use that image nginx will be installed, and our application too.
- We can achieve this with a bootstrap script as we already discussed earlier but when we use the bootstrap script it will take some time to install the 
  application first it will install the instance then it will run the app but with the custom image, this time will be saved.
- There are 2 ways of creating the image:
  1. We can directly create an image from the instance by going to instance > Select the instance > action > Create image
  2. We can create the snap of the root volume of that instance then going to EBS > Snapshot > Select the snap > Action > Create Image
- Now once the image is created then we have 2 ways to create an instance from AMI
  1. Go to AMI > Select the AMI > Launch the instance from AMI
  2. Go to instance > select option 'My AMI' > and you can see the AMI will be there and we can select that AMI and create the instance
- Take note that the creation of the Image will take time based on the size of the volume.
- And if we have created any service in that AMI then make sure that we have enabled the service or else while creating the image we need to create one 
  the bootstrap script that will restart the service.

### Share Your AMI with other AWS accounts - Delete Your AWS AMI
- We can share the AMI image by simply going to AMI > Select the AMI > Action > Edit AMI Permission
- Here we can make our AMI public so anyone can use it or we can also provide the account name to whom we want to share so we can share the AMI.
- We can Copy the AMI image to another region by simply going to AMI > Select the AMI > Action > copy AMI > select the region want to copy > Copy AMI
- We cannot delete the AMI directly, first go to AMI > Select the AMI > Action > Deregister AMI
- Once it is done then go to the snap and delete the snap after that our AMI is deleted completely.

## Elastic Load Balancer in AWS (ELB) - Classic Load Balancer(CLB)
- Now we have one server and the server capacity is to handle 50 users but suddenly users increased to 1000 then the load increased on the server and the response got slow as the users increased load increased and at the one-moment server will hand or chock and will stop responding.
- To prevent this thing to happen system is using a load balancer. 
- Now what is the load balancer?
   - Load balance will manage the load of the server means when we make any request it does not go to the server directly, it goes to the load balancer 
     and then the load balancer will check and assign to that server that has a lower load.
   - It will use the round Robbin rules means the first request is assigned to the first server then the second request assign to the second server and 
     so on.
    
     ![Load BAlancer](https://github.com/007chiragshah/AWS/assets/131476637/4d9f02c9-0685-4d38-be2e-ceb04d22e1f3)
- There are 4 load balancers supported by the AWS:
  1. Classic Load balancer
  2. Application load balancer
  3. Network load balancer
  4. Gateway load balancer

1. Classic load balancer:
   - This balancer is outdated so not recommended to use this load balancer.
   - This load balancer is supported in the application layer as well in the transport layer.
   - To create the classic load balancer simply go to path: EC2 > Load balance > create Load balancer > Classic load balancer > create
   - Then follow the below steps:
   - Step 1: Define Load Balancer
     
      ![step_1](https://github.com/007chiragshah/AWS/assets/131476637/2d55bf61-f79a-4b92-8e08-a86dff3481d5)
          
     - 1st Provide the name of the load balancer
     - 2nd point Leave it as it is
     - 3rd Point is to Create an internal load balancer -- This means if you select this then you cannot access this load balancer from the public 
       ip and only from system or client which is in your network can access it. So in this case do not check it 
     - 4 & 5 leave as it is
     - 6th Need to configure the from which port the request will come (left side) and then on which port of instance it will transfer (right side) 
   
   - Step 2: Assign Security Groups
     
      ![step_2](https://github.com/007chiragshah/AWS/assets/131476637/81b975b0-4028-4dc7-ad82-b7cc26cbf954)
          
     - Need to create the security group. We can select from the existing group or we can create the new one.
     - Here we will create the new security group 
  
   - Step 3: Configure Security Settings
     - This is just a message "Improve your load balancer’s security. Your load balancer is not using any secure listener. If your traffic to the 
       load balancer needs to be secure, use either the HTTPS or the SSL protocol for your front-end connection. You can go back to the first step 
       to add/configure secure listeners under the Basic Configuration section. You can also continue with current settings."

   - Step 4: Configure Health Check

     ![step_4](https://github.com/007chiragshah/AWS/assets/131476637/2931f65a-e43d-4d19-96e1-a51267217d35)

     - It means that when any server of load balance then we wish that our load balancer will not send the request to that server and only sent it 
       to the healthy server, so we can achieve that in this step.
     - Remember that if we are making any app then we have to create one web page or the rest API in our app that will help us to check whether the 
       app is alive or not by making a request to the web page and if we are getting a response of 200 means the app is alive and we can access that
     - In this case, we will access the index.html page to check the server health and also will ping on port 80
     - Advance Detail
         1. Response Timeout - This means when the load balancer made the request to check server health then it will wait for the time we have 
                               provided suppose 5 sec then it will wait till 5 sec and if we did not get a response within that time it will 
                               consider that it is failed (Time to wait when receiving a response from the health check (2 sec - 60 sec).)
         2. Interval - Amount of time between health checks (5 sec - 300 sec).
         3. Unhealthy threshold - Number of consecutive health check failures before declaring an EC2 instance unhealthy.
         4. Healthy Threshold - Number of consecutive health check successes before declaring an EC2 instance healthy.

   - Step 5: Add EC2 Instances
          
    ![step_5](https://github.com/007chiragshah/AWS/assets/131476637/4c410953-0c9a-4df9-8de6-ea75f6aeabd4)
       
     - In this, we need to select the instance we want to add to the load balancer
     - In CLB cross-zone load balancing is by default enabled and it means Cross-zone load balancing distributes traffic evenly across all t 
       targets in the Availability Zones enabled for the load balancer.

   - Step 6: Add Tags Add the tag
   - Once all steps are done then click on review and create
   - Once the review is done then click on create and then our load-balancer will be created. 
   - Once it is done go into the load balancer and we can see that our load balancer is created.
   - Now we can access the load balance by using DNS given in the description
   - Now once we run that in UrL we can get different responses from different servers every time when we refresh the page. It means our LB is 
     distributing the traffic to different servers.
   - Now there is one problem we can also able to access our app with its IP but when we have configured the load balancer then these things should not 
     be happening
   - So to avoid this we need to remove the HTTP rule from the security group for all 3 instances and instead of this we need to add the rule for the 
     HTTP port in the source we need to select the security group that we have created in the load balancer.
   - First, remove HTTP from all groups and then add Classic load balancer's security group in one instance only and then try to access the load balancer 
     and refresh the page then you can see we are getting responses only from 1 server as our 2 servers are out of service.
   - This proves that we are getting high availability means as our other 2 servers are not reachable then our load balancer not sending the traffic to 
     those servers.
   - Now made the same changes in the other 2 servers in the security group
   - We can add/remove instances from the load balance by simply going to load balancer > select the load balancer > Instances > edit instance
   - Remember AWS load balance always provides load balancing, high availability, fault tolerance
   - Our classic load balancer will work on the application layer and as well on the transport layer.

   - Delete Classic Load Balancer
     - simply go into EC2 > load balancer > select the load balancer > Action > delete.


2. Application Load Balancer | Layer 7 Load Balancer
  - In the classic load balancer we are assigning the instances to the load balancer so whenever a request comes on the load balancer it will be 
    redirected to the instances which are attached to it.
  - In the case of the application layer when the request comes on the load balancer it will be redirected to one target group and the target group is 
    nothing but a group of multiple instances. So in the future, if we create a new EC2 instance and add that instance to the target group so on that 
    instance also traffic will start to come.
    
    ![Application_load_balancer](https://github.com/007chiragshah/AWS/assets/131476637/591fcd5a-a302-45c8-a948-abd148ca4a57)

  - Here you can see in the image User making requests to the load balancer and then load balance assigning those requests to target groups.
  - As shown in the image 2 target groups are created one is orange and the other is green as we discussed only the target group is also fine but there 
    are cases like if we want if the user made the request from a laptop then a request will go to one group and if requests come from mobile then it 
    will go the other group. This is one scenario but there are lots of cases and according to a case, we can create single or multiple groups as we can 
    create N number of groups based on our requirements.
  - Before creating the Application load balancer first we need to create the target groups that we can create by simply going to the below path:
    EC2 > Load balancing > Target Groups > Create target group
  - Now in the image, it is shown that we can include instances in the target group but there are more that we can insert into target groups such as IP 
    addresses, Lambda functions, and the Application Load balancer itself.
  - Follow the below steps to create the target groups:
    1. Select what you want to contain in your target groups.
    2. Give the name of your target groups.
    3. Select which port the application is running.
    4. Select the VPS and protocol version.
    5. Configure the health check as we have done in the Classic load balancer
    6. Add the tag and then click on next
    7. Select the instances you want to add to this target group
    8. Select the port for instances and then click on "include as pending below"
    9. click on the create target group.
  - As we can see our target groups are created but the load balancer is showing as non-associated as we haven't created any application 
    load balancer yet.
  - Now to create the application layer go to the path: EC2 > Load balancer > create the load balancer > Application load balancer > create
  - Now follow the below steps to create the Application load balancer
    1. Give the name of the application  load balancer
    2. select the scheme and IP address type.
    3. Now in network mapping select the VPC and Availability zone as Select at least two Availability Zones and one subnet per zone. The 
       load balancer routes traffic to targets in these Availability Zones only. Availability Zones that are not supported by the load 
       balancer or the VPC are not available for selection.
    4. Now you can create a new security group or select the existing security group, In this case, we will select the security group that 
       we have to create while creating Classic Load balancer as we have already configured that security group into instances so only from 
       that security group load the balancer can make the request on port 80.
    5. Now configure the lister and routing, listener means when we configure the port so whenever any request will come will redirect to 
       routing in which we can choose the target groups on which we want to make redirection.
    6. Click on Create load balancer.
  - Now go into the load balancing there our load balancer is created now we can take the DNS of that load balancer and we can check if it 
    is distributing the requests on different instances or not.
  - Now Out application load balancer is made on the application layer which is the topmost layer and it has all the data like on which port 
    the user making a request, and for which path the request is coming (ex- learning-ocean.com/tutorial) here tutorial is one path of the 
    application, etc.
  - So as it has all the knowledge so can we divert the requests based on path, port, etc if a path is tutorial (ex- learning- 
    ocean.com/tutorial) then requests go to one target group, and if the path is search (ex- learning-ocean.com/search) then the request 
    goes to other group and so on. And the answer is yes we can do that.

  - Path Base Routing in Application Load Balancer:
    - We will create 2 groups so that if we made requests from 'http://alb-2064372319.ap-south-1.elb.amazonaws.com/' then it will go to one 
      target group and if we make requests from 'http://alb-2064372319.ap-south-1.elb.amazonaws.com/test' then it will go to another target 
      group.
    - So that we can assume that different URL requests are goes to different target groups,  and if want to make it for internal use like 
      if requests coming on /word then go to one target group and if other than goes to another target group.
    - So we have one group already created so will create another group for /test/
    - For that group, we need to create another instance and in this case, we will create two instances in such a way that when we made any 
      request to localhost/test then it will give the output. And to do that we need to create one directory name test under /var/www/html/ 
      and then in that test we will create one index.html file. We can do that by using data also using the bootstrap script.
    - Once instances are created, create the target group the same as we have created earlier.
    - Once group is created go to the path EC2 > Load Balancing > Select the load balancer > Listenr > select the listner > Action > 
      listener details > Rules > Manage rules > click on + near by rules > Insert rules
    - Here we can add different conditions like host header, path, HTTP header, HTTP request method, query string, and source IP. In our 
      case, we will select the path and then give the value as /test/ and then select the action as forward to and select the target group 
      and then click on the save
    - Here we can use the different use cases like platform=mobile, /API/, query string = search, etc.
  
  - How do Get a Client IP address on Application Server?
    - When we access the instance directly then you can see in the log '/var/log/nginx/access.log' We are getting the IP of the client when 
      the request is made in this case it is of my system IP as I made a request from my system.
    - But when we made the request to the container through the load balancer we are getting the container's IP in the logs and not getting 
      the client IP.  And to do so we need to add below lines into nginx.conf file which is located at /etc/nginx/ path.
      log_format main 'new log -> $remote_addr - $remote_user [$time_local] "$request" '
                        '$status $body_bytes_sent "$http_referer" '
                        '"$http_user_agent" "$http_x_forwarded_for"';
        access_log /var/log/nginx/access.log main;
    - Here 'http_x_forwarded_for' is used to display the client's IP. Once it is done again check in the logs if the client IP is coming or 
      not if we made the request on instance through the load balancer.
    - As we have checked now client IP is coming while we made the request to instance through the load balancer. 
    - there are different load_balancer attributes by which we can get the desired output log for example as of now attribute "X-Forwarded- 
      For header" is selected as "append" hence we are getting client IP value but when we change it from "append" to "remove" the value 
      will not come in the log.
    
      ![load_balancer_attribute](https://github.com/007chiragshah/AWS/assets/131476637/f48e6bc1-3cc7-4bf1-b5f6-7f93a827b632)

    - As you can see in the image there are multiple attributes so need to study them then you can use them when needed.
   
  - Stickiness And Custom Page Routing in Application Load Balancer
    - What is stickiness?
      - Suppose we have 2 instances and when we made a request it goes to one server and then the second request goes to the second server and so on.
      - Now when the first request goes to one server and on that instance stickiness is on then all the other requests will also go on the same 
        server and it will not go to the second server until this server has some issues.
      - We can set the time for stickiness on like for 1h, 2h, etc. So when it comes to use like if we want for some time all the requests should 
        come on this server only then we can make it on for some specific time.
    - How to edit stickiness?
      - We can enable stickiness in two ways:
        1. On the Target Group level
        2. In Group instances
      1. On Target Group
        - Simply go to path: EC2 > load balancing > select application load balancer > select Listener > Action > see details > Edit
      2. In group instance
        - Simply go to path: EC2 > load balancing > Target Group >  Attributes > Edit attributes > at last you will stickiness
  - In both the setting and working is the same just on the 1st it will send all the requests for a specified time to one target group on which first 
    the request goes and in a second when the request goes to that group in that group it will go on only one server for a specified time on which 
    the first request is gone.
  
    ![cookie_in_request](https://github.com/007chiragshah/AWS/assets/131476637/e560878b-eac3-4eae-925f-80d4be763932)

    ![cookie](https://github.com/007chiragshah/AWS/assets/131476637/708c2de1-2c62-4b1e-bdaa-750ef034cf24)

  - While enabling the stickiness on the instance level it will ask to select a load balancer-generated cookie or application-based cookie.
  - As we have made a simple application we will choose the load balancer-generated cookie.
  - So when the request is being sent it load balancer will generate the cookie and it will be stored so that when a second time request comes it will 
     check on which cookie it has sent the request so it will be sent on the same cookie again until that cookie is not expired.
  - Same you can see in the below image that the cookie is stored and the request goes only on one server until cookie time will not expire.
  
  - Custom Page Routing
    - As we have discussed earlier that we can do the routing based on path, HTTP header, HTTP request method, etc. So in the path, we can add the custom 
      path routing too.
    - Simply go to the path: EC2 > load balancing > select App load balancer > listener > select listener > action > see details > rules > manage rules > 
      click on + besides rule > insert rule
    - Here you can select the 'Path' in IF and Then select the fixed response so you will get the error code 503 and you can return the response in plain 
      text, html, javascript, JSON, CSS.
    - Here we selected the path as /error and in response we returned in plain text "this is an error page" and save the rule.
    - Now try to access DNS/error it will display this error.

4. Network Load Balancer | Layer 4 Load Balancer
- In this load balancer is also the same, as here also need to create a target group and need to assign the traffic to that group.
- This load balancer is not smart as an application load balancer as it does not have all the data.
- This layer has only data of port and IP so it will redirect the request to that port or IP.
- Network Load Balancers are capable of handling millions of requests per second securely while maintaining ultra-low latencies. 
- To create the network load balancer need to create the target groups and you can also create groups while creating the network LB
- To create a network load balancer simply go to the path: EC2 > load balancing > create load balancer > network load balancer > create
- Now follow the below steps to configure and create the load balancer
  1. Give the name of a load balancer.
  2. Keep the scheme and IP address type as it is
  3. Keep Network mapping as it is and select all the zones in the mapping
  4. In listener we can add different ports and based on that we can redirect the request to the target group but in this case, we keep only one 
     listener TCP with port 80.
  5. Create the target group as we have created in the application load
  6. then select the target group which is created.
  7. Create a load balancer.
- Once it is done you can see in target group > targets are showing as unhealthy because we have used the CLB security group role 
  in all the instances so need to remove that rule and update the rule for HTTP to access it from anywhere.
- Once all instances come in a healthy state try to access the load balancer with its DNS
- We can see that by refreshing multiple times it is sending the request on the same instance but the actual load is balancing but its response is so 
  fast that we cannot see it.
- So we will create one shell script and will hit 10000 requests and then you can see that it is making requests on different servers.

## AWS Launch Template - Auto Scaling Group ( ASG )
- Take a note that instead of template we can launch the configuration under EC2 > Auto Scaling > Launch configuration.
- It is same as the launch template but AWS is not recommended to use this and it recommend to use Launch Template.

### Why do we need Auto Scaling?
- Suppose we are hosting one web application and we expected 1000 users at the start of the website so we designed our infra accordingly but after the 
  website launch, we got the users around 1 lakh. So now what happens is that our server starts responding late and at one moment they will stop 
  responding as the load increase.
- There is also the possibility that it happens vice versa means we expected 1 lakh users and we build our infra accordingly and we get only 1k users so 
  our money will be wasted.
- So in such a scenario, auto-scaling comes into the picture what it does when the load is increased will increase the server capacity so our web 
  application can easily take the load and when the users decrease it will decrease the server capacity accordingly. All the things will be done 
  automatically.
- There are so many live examples such as HotStar when there is Ind v/s Pak match the user's load is increased when there is not much interesting match 
  the load will decrease, then online e-commerce sites like Flipkart, Amazon, etc. when there is a sale there is a high load on this application, and 
  once the sale is over server load will decrease, the same as on the university website when there is any result announced the load is increased else 
  there is not that much of a load.
- These all are live examples and we have seen this in real-life examples.

### Types of scaling
1. Vertical Scaling
2. Horizontal Scaling

1. Vertical Scaling:
   - Suppose we expected the 1k users so we have set up one t2.micro server. Now the load is increased so up to 1000 users t2.micro will handle but when 
     the users are increasing we need to update the server capacity like its CPU core, RAM, HDD, etc. In short, we are resizing the server, and it's 
     called vertical scaling.
   - Use case - Like we are using a license-based OS so, in that case, we can only able to resize the server as per the load because if we will increase 
                the server the license cost will be high. 
              - Then it will be used in the database server.
 
2. Horizontal Scaling:
   - In horizontal scaling, as the load increases we will increase the number of server under the load balancer, and as the load decrease we will 
     decrease the number of servers from the load balancer.

- Now in the case of horizontal scaling AWS must know what the will be server configuration like its OS, Instance type, Network mapping, security group, 
  etc. Because if AWS knows all these things then only it will create the server automatically.
- To do so go to the path EC2 > Instances > Launch Template > Create new Launch template.
- It will be the same as we are creating the instances so fill in all the details and click on the 'create new launch template'.
- Now we have the requirement that anyhow our 1 server should be up and running.
- So as in docker swarm orchestrator is managing all these things the same here Auto Scaling group will manage this thing.
- So Simply go to the path: EC2 > Auto Scaling > Auto Scaling group > create Auto scaling group
- Now to create a group follow the below steps (as of now will leave most thing default):
  1. Give the name of auto-scaling
  2. Select the template we have created and then click on the next.
  3. In the network Keep VPC as it is and select all availability zones
  4. Keep Instance type requirements as its as now but we can override the template such as instance type, version, etc.
  5. As of now we are not assigning it to any load balancer.
  6. In health check we are providing Health check grace period it means after instance launch it will wait for this time period and after 
     that it will check the instance health.
  6. All the things keep as it is and click on the next
  7. Here we need to configure the group size 
     Desired Capacity  -- Means how many instances we want to stay up and running 24*7, it should be within the min, max limit
     Minimum Capacity  and Maximum Capacity -- Means it is the limit of min and max
  8. click on next > next > next > create auto scaling group
- Now group is created and we have set the desired capacity 1 and currently we have not created any instance so it will crate instance 
  automatically as we mentioned that 1 instance should be up and running.
- Now when you change the desired capacity to 3 it will create more 2 instances automatically. It will not create instance in one zone if we 
  selected the 2 availability zone it will create zones in that both zones so if one availability zone is not available we can still access 
  the application.
- This is how auto scaling group is working and once you delete the group the instances created with this group will also get deleted.
- We can check all the activity logs in activity tab in Auto Scaling Group like instance creation, deletion, failure, etc.

### Auto Scaling in Action - How to Enable Automatic Scaling
- Need to create template same as we have created just change is need to create new security group and allow http and ssh ports.
- Once it done create the ASG group as it is er have created earlier
- We can set the Auto scaling policy in 3 ways as below
  1. Scheduled actions:
     - Scheduled scaling helps you schedule capacity ahead of anticipated load. Like you know when the load is going to increase so can plan 
       ahead of it. For example if i have e-commerce site than i know i have load when there is sale, then if i have OTT platform i know 
       when any a most waited series come i have extreme load so in such cases we can schedule the auto scaling.
     - To create a scheduled scaling action, you specify the start time when the scaling action should take effect, and the new minimum, 
       maximum, and desired sizes for the scaling action.
     - At the specified time, Amazon EC2 Auto Scaling updates the group with the values for minimum, maximum, and desired size that you 
       specified.
     - You can specify the schedule for scaling one time only or provide details for scaling on a recurring schedule.
  2. Predictive scaling policies:
     - Predictive scaling forecasts load based on your Auto Scaling group's history. It scales out the group in advance of forecasted load, 
       so that new instances are ready to serve when the load arrives.
     - Predictive scaling works with CPU utilization, network in/out traffic, the request count to an Application Load Balancer target 
       group, and custom metrics.
     - You can use predictive scaling to improve availability for applications whose workloads have predictable daily or weekly cycles.
  3. Dynamic scaling policies:
     - There are 3 type of Policy:
       1. Simple Scaling Policy: 
          - With Simple scaling, you must create alarms in Amazon Cloud Watch
          - In this policy we simple need to mention the policy name
          - Then need to set cloud watch alarm means we can set that when our cpu utilization increased more than 50% we want to add one 
            instance. so cloud watch alarm will check CPU utilization continuously and increase the server when load increase and remove the 
            server when load decrease.
          - Then we can mention the action based on cloud watch alarm add, remove or set and in this we set with percentage also like if CPU 
            utilization increase 10% then add 1 instance etc.
       2. Step Scaling Policy:
          - With step scaling you must create alarms in Amazon CloudWatch, and then define two policies, one for scaling out and the other 
            for scaling in.
          - Step scaling can make bigger or smaller size adjustments based on the metric value, while simple scaling always makes the same 
            size adjustment.
          - The configuration is the same as Simple Scaling Policy just difference is we can add different steps.
       3. Target Tracking Policy:
          - When you create a target tracking scaling policy, Amazon EC2 Auto Scaling automatically increases and decreases capacity in 
            response to varying usage levels.
          - We can configure it as below:
          - Give the policy name.
          - Select the Metric Type, in our case we will take Average CPU Utilization.
          - Mention the target value, for example, we mentioned 40 so when our CPU utilization increased by more than 40% it will add one 
            instance. Take note it will count average CPU utilization.
          - Instances need, in this, we need to mention the time after how much time this instance will get included in metric as it is 
            working on average CPU so metric also read the CPU utilization for this instance. Then click on create

- Here we have created Dynamic scaling policies as in predictive we need the data and in schedule, we need to set fix schedule and dynamic scaling 
  policies we have used Target Tracking Policy as in the other 2 we need to configure the cloud watch alarm as this is yet pending.
- Now we will increase the load on CPU manually by using the 'stress -c 5' command.
- This will make CPU utilization 100% and after some time according to our value which is 40%, it will add  2 more instances.
- Same we can verify in the activity log by going to path EC2 > Auto Scaling > Select the ASG > and go into activity.
- Now we have decreased the CPU load by terminating the stress command and we will wait to terminate the instances as the load is decreased.
- But after some time instead of decreasing the instance one more instance got added because our cool-down time is less.
- Now cool-down time means Changing the amount of time after a simple scaling activity completes before another scaling activity initiated by simple 
  scaling policies can start. You can configure the length of time based on your instance startup time or other application needs. the Cooldown periods 
  help to prevent Amazon EC2 Auto Scaling from launching or terminating additional instances before the effects of previous activities are visible. We 
  can edit cool-down time in an advanced setting of ASG.
- Behind the scene, there is a cloud watch is working to generate the alarm we have set the threshold value for CPU 40% so the cloud watch continuously 
  watching it and once it crossed the threshold value it generates the alarm and our instance got created and same when the load decreases it again 
  generate the alarm.  Same you verify by going to cloud watch > Alarms.

### Auto Scaling with Load Balancer
- In this, we will create the ASG with the earlier created template and if the template is not created you can create the template as we have created 
  earlier.
- Then Created ASG as we created earlier only difference is this time we will make some configuration in the load balancer section as below:
  - First, we got the option No LB/ Existing LB/ Create new LB so as we don't have existing LB we will select Create New LB.
  - There we will get options for Application LB / Network LB, so we will go with the Application LB
  - Then the LB name comes automatically, you can modify the name if you want
  - Then In the LB scheme we will get Internal / internet facing, so we will select internet facing as we want to access from the internet.
  - Then VPC keeps it as it is and will select the HTTP port, and in the target group, as we don't have an existing target group will select Create 
    target group, it will create the target group.
  - Then we can select the health check EC2 / ELB so we will keep EC2 as it is  and then click on next
  - On the next page for size only change the max size to 10 and desired 2.
  - Then in scaling we can scaling policy optional and manually change the desired or we can select the target policy as we have discussed earlier and 
    manually will increase the CPU load, so will select the Target tracking scaling policy.
  - Then click on next > next > next > create ASG.
- Now run the command 'stress -c 3' on both instances as it is taking average load and then wait for some time it will create more instances and then add 
  them under your load balancer.
- Then again check with the LB DNS and see how our traffic will go to all 4 instances in which 2 are newly created instances.  
- Then stop the command on both instances and after some time instance will get deleted and again traffic will go only on those 2 instances.

***
## 
- When we create the instance there are some features in an advanced setting so we will discuss about that.
- Shutdown Behaviour:
  - In this, we will get the option either stop or terminate means when we are doing instance shutdown then the instance should be stopped or terminated 
    , and the difference between stop and terminate is when we select to stop it will stop the instance when we perform the terminate action on the 
    instance, and later on we can able to start the same instance but if we select terminate then it will terminate means delete the instance when we 
    perform terminate the action. So we will select the Stop option.
  - The instance behavior when an OS-level shutdown is performed. Instances can be either terminated or stopped. If no value is specified the value of 
    the source template will still be used. If the template value is not specified then the default API value will be used.
- Stop - Hibernate behavior:
  - There is a difference between stop and hibernate, if we stop any instance and start again then it will start from scratch and all the data in RAM 
    will be lost but in case of hibernation the RAM data will be stored in the root volume, and then start again the data will again be moved to RAM so 
    it will start when we leave at the time of hibernation.
  - Hibernation stops your instance and saves the contents of the instance’s RAM to the root volume. You cannot enable hibernation after launch. If no 
    value is specified the value of the source template will still be used. If the template value is not specified then the default API value will be 
    used.
- Termination protection:
  - If enabled, the instance cannot be terminated using the console, API, or CLI until termination protection is disabled.
- Stop Protection:
  - You can protect instances from being accidentally stopped. Once enabled, you won't be able to stop this instance via the API or the AWS Management 
    Console until stop protection has been disabled.

***
## How to create Reserve Instance - How to attach multiple NIC
###  How to attach multiple NIC (Network interface card)
- When we create the instance there is only one NIC is attached but we can attach the multiple NICs to a single instance.
- To do so go to the path: EC2 > Network Interfaces
- Click on Create a Network interface
- Give the name for the network interface
- You can select IP auto-assign/ or you can select to give custom IP, We will choose auto-assign
- Then select the security group from the existing one and click on the Create network interface.
- Once it is created you can select the interface > action  > attach > select the instance > attach
- Once it done you can check simply go to EC2 > Instances > select the instance  > in Network tab
- Or also you verify by connecting the instance run the command 'ifconfig' or 'ip -a' you will see their new network interface as eth1
- Then detach that network interface and check again eth1 will be also removed.

### How to create Reserve Instance
- To buy any reserve instance simply go to EC2 > Instances > Reserve Instance > Click on Purchase new reserve instance
- There you need to fill in some details as below:
   - Which platform do you want?
   - Tenancy Means you want a dedicated or default instance
   - Offering Class Convertible or standard
   - Instance Type
   - Term periods like 1 to 12 months or 12 to 36 months
   - Payment Options like All upfront, Partial Upfront, No Upfront
   - Then click on search
- So based on your selection you will get the list of reserved instances with their pricing so then you can select according to your reliability and add 
  it to card and buy it.
- Now one question is when we create any instance it is not showing an option to select a reserve tenant so how we can use this instance?
- So its simple answer is AWS is manage these things by its own means if you are creating the same instance as you bought the reserver then AWS 
  automatically counts it in the reserve instance and in billing its pricing will be according to the reserve instance.

***
# IAM Service ( Identity and Access Management )

## Why do we need IAM service?
- Suppose I am an AWS manager and there are 500 in my organization so I will get multiple requests from the users like to create EC2 instances, Create a security group, create S3, etc. So as a single person I am not able to verify and complete all these requests so what I will do is I will make one team of 10 people and will assign different tasks to different people say one person will manage EC2 requests like it is valid or not and fulfill the request, another person will see all S3 requests, another one will see network and security related requests and so on.
- Now when I create a team I need to take care that whoever is looking at EC2 requests has only the right to see EC2 and not others same as other persons in my who have the task have the same service rights only. 
- So to manage these things IAM comes into the picture in AWS and this is a global service means we do not need to create an IAM role region specific when we create an IAM role it will available in all the regions and availability zones.

## Create the first IAM user
- First, we will create the user without permission
- So to create the user follow the below steps:
  1. Go to the path IAM > Users > Create User
  2. Provide the user name.
  3. Provide user access to the AWS Management Console to manage user access in IAM only.
  4. select I want to create an IAM user
  5. In Consol password select the custom password and provide the password / You can also use the Autogenerated password
  6. As now uncheck the Users must 'create a new password at the next sign-in' as we don't want to change the password.
  7. As of now we are not giving any permission so just click next and then click on create user.
- Once the user is created there will prompt with user details so you directly mail the details to user or you can copy the details and login
- In user list on top right side you can see the region 
- You can log in 2 ways first using the URL given in that prompt and entering the username and password
- Another way is open the console URL select the IAM user and provide the account number which will 8 digits of starting URL 
  'https://092720658756.signin.aws.amazon.com/console' and then enter the username and password.
- Once login go in to the EC2 service you will see an error as 'API Error' and now go into instances it will show the message as 'You are not 
  authorized to perform this operation.'
- So we can check any service as we haven't give any permission it will show the error.

***

- Now we will give the permission for EC2 for that go into IAM > users > select the user > click on user name > permission > Add permission
- In that select the attached policy directly where you will find all the created policy for all service so we will search for EC2 and will 
  select the policy name as "AmazonEC2FullAccess".
- click on next > add permission.
- Now again login with the user chirag and check in EC2, you have all the rights same as root user but only for the EC2 service.
- For other you will face the same error same verify by go into IAM service you will see the error "Access denied"
- Now assign read only permission for IAM service to that user same way we have given above.
- Now again go to the IAM service you can have read rights but when you try to create or modify something you will get the error.
- Now create another user and now give the permission while creating the user, it is same as we have given the permission as above.

### AWS IAM Service - Groups in AWS
- To create the user group simply go to the path: IAM > Access Management > User Groups > create group
- Now follow the below steps to create the group
  - Give the name of the group
  - you can choose the user you want to add in the group from existing user but in this case we will not choose
  - Now select the policy you want to assign to that group  then click on the create group
- Now again create the new user as we create earlier and this time we keep auto-password generate but here in permission we will choose 
  option add user in group instead of attach policy directly.
- So the user will be added in that group and have all the policies which we have applied on the group.
- We can verify the same by going to user > Permission
- Now we can see the group name in the user list against the user which we have added in the group and also one more permission is 
  'IAMUserChangePassword' which is because while creating the user we have enable the option 'create a new password at the next sign-in' so 
  when the user will login he needs to change the password so the password details will only have with that user only. And same we can 
  verify in the user group 
- we can see the user 1 against admin group as we have added only 1 user in that group.
- Now create another group with EC2 rights.
- Now create one more user and assign that user to both the groups Admin, and developer so this way we can see that we can add one user to 
  multiple groups.
- Now check the user permission and we can see user has the permission of both the group and also in user list we can see both groups name 
  in the Groups field.
- Now We can also copy the permission of existing users, while we create the user then that time instead of selection policy or group choose 
  the option COPY permission, and in that, you will choose that users permission will be copied to this user and if we select the user 
  who is added in any group so this user will also be added in that group and will inheritance that groups permission.

### AWS IAM Service - Password Policy
- Why we need a password policy because if your admin user's password gets to lick and the admin user has all the access to your account then that 
  password might be used for hacking and might be hackers can delete your instances and make your website down or else they can create highly costed 
  instances.
- So we need to use the password policy to keep our account safe.
- Go to the IAM > Access Management > Account setting > Password policy > Edit
- So there are multiple policies for password strength and other requirements.
- So You can set the policy as per your choice and click on the save changes.

### AWS Multi-Factor Authentication (MFA)
- First, we will assign two-factor authentication for the root user.
- Go to the IAM > security credential > Multi-Factor authentication > Assign MFA
- Give the device name, and select the MFA device (As we don't have other devices except for mobile) so we will choose the authenticator app
- Then click on the next, here we can see multiple supported apps we will download Google authenticator on Mobile, and here click on QR code in step 2
- Download the Google Authenticator on mobile and open the app > click on add code > Scan QR code
- Once you scan the QR you will get 2 codes in that app enter that in step 3 and click on Add MFA
- You can see your MFA is getting added and same you can see in the list.
- Now log out from your account and log in again then it will ask for MFA code.
- when you want to disable this you can simply go to the same path and select the created MFA and click on the remove.
- Same way you can create the MFA for IAM users, go to IAM > Users > select the user > Security Credential > Assign MFA

***
## How to use AWS CLI - AWS Configure - How to Create AWS Instance Using CLI
- To access the AWS from cLI follow the below steps:
  1. Create one user Without giving a password and add it to the Admin group which has all rights of the AWS.
  2. Then select the user > Security credential > Create Access Key > Select Command line interface > mark on the check box at last  > Next > Create 
     access Key > Download the .csv file > Done
  3. Download the AWS CLI from the link - https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html as per your OS type
  4. Once it downloads install the app by just clicking the next > next > next > Finish
  5. To check if it is properly installed or not open CMD and type the command 'AWS --version' if it gives the proper output then okay otherwise 
     troubleshoot the issue
  6. Then In CMD to login to AWS type the command 'AWS configure'
  7. It will ask for the access key ID and secret access  key so open that file which we have downloaded with text editor format
  8. Then it will ask for the default region and output format simply press enter for both and you are successfully login to AWS CLI
- Now you can able to create the instance, view the instance, and able to do all the things with CLI
- Now to check the commands we can simply run the AWS --help it will list out all the services and other things
- In service list we will find the EC2 so to check Ec2 related commands run 'aws EC2 -- help'
- Here we will find options that we want to check so by this type we can perform the various operations
- We can check the instance by  using the command 'aws ec2 describe-instances --region ap-south-1'  here we must need to mention the region  name
- It will list out all the details of the instance
- now we will try to create one instance with CLI
  - We run the command 'aws ec2 help' to get the different commands with CLI for EC2
  - We will find the command run instance, now we know we need the image, instance type and region to create the instance.
  - Now we got the command for instance run but how to pass other values so to check that run 'aws ec2 run-instances help'
  - so we got how to pass those value which is as --image-id, --instance-type, --region so we will pass this with the command
  - Now we know the instance type is t2.micro, the region is ap-south-1, and the image id we will take from the existing region from the AWS console.
  - So now the whole command will become as below
    - aws ec2  run-instances --image-id=ami-0f5ee92e2d63afc18 --instance-type=t2.micro --region=ap-south-1
  - Now you can verify the same on AWS console our one instance will be ready.
- To downloadAWS cLI on linux will be the same URL as mentioned above.

### Handle Multiple Accounts
- We can log in with multiple accounts on CLI but we need an access key for each as we can acess new accounts with the same access key which is already used but best practice is used different keys for different account.
- So create 2 users in IAM and create the access key for that users.
- Now go to the CLI and run the command 'AWS configure --profile account_name' #here you can keep any account name
- When you press enter it will ask for the access keys and in the region also enter different region to check if the same user working in all regions.
- Same way configure the different accounts.
- Now run the command 'aws describe instances and it will list out the instances from first account we have set as this account is set default.
- You can check which account is set default with command 'aws configure list-profiles'
- You can also change the default account with the command 'set AWS_DEFAULT_PROFILE=profile_name'
- If you want to see ec2 instances of another account then need to run the command: 'aws ec2 describe-instances --profile=profile_name'
- If you have not set the region for that profile at the time on configure then you need to provide region value too with the command

***
## What are AWS Roles & How to use AWS CLI without Access Id and Secret key
- Why we need AWS roles?
  - When we create any user with access key and configure it in AWS instance then that credentials will be saved in .aws folder in /root 
    directory so we only need to provide the access key only once. To verify that delete that .aws folder and try again.
  - But now issue is if someone got the access of that instance then our access key is not safe so it is not practically good idea to store 
    the access keys in the instance.
  - So to overcome that IAM role comes into the picture.
- We can assign the role to EC2 instance that and same role we will assign to that user so when we login with cli it will not ask for the 
  access keys.
- We can configure the IAM role to not only EC2 instance but also Lambda functions or other services.
- Now to create an IAM role follow the below steps:
  1. Go to the path: IAM > Roles > create role
  2. In Trusted entity type select the AWS service and EC2 as we are assigning the role to EC2 service
  3. click on the next
  4. Select the policy and click on the next
  5. Give the name of the role and click on the create user
- Still we face the issue to configure AWS cli without access key because we have not assign the IAM role to EC2 instance in which we are    
  doing the configuration.
- To do so go to the path: EC2 > Instances > select the instance > Action > Security > Modify IAM role > select the role > update IAM role
- Now try again and we are able to access that account without access keys but remember as we have done only for EC2 so only EC2 command 
  will run without access keys.

***
## What/Why is CloudShell || IAM - Access Advisor || IAM - Credential
### What/Why is CloudShell 
- We can run cloud shell from go to instances and there is on top right side before bell icon cloud shell icon is given
- It is used when we have to work on AWS CLI as there are some features that only can be run on AWS CLI but for that on other tool like own 
  linux OS or on windows we need to install the AWS cLI then need to create the access key and assign the IAM role is only to work for 
  sometime.
- So to avoid that we can work on the cloud shell and on cloud shell AWS CLI is by default installed.
- Whichever region we have select AWS CLI by default work on that region.
- So cloud shell is the best option when you need to work for sometime on AWS CLI.

### IAM - Access Advisor
- We can see the IAM Access Advisor on path IAM > User > select the user > Access Advisor
- There we can see that user has accessed which services.
- Now we have one question how it is helpful so as a AWS admin we need to give the least permissions to the user now suppose we have given 
  the EC2 full access to the user and when we check this access advisor and see that he has not using all the EC2 features so we can remove   
  that not used features or services or we can ask user that if he is not using so why he has request for that.
- Same we can verify in the case of User Group, there we will find that which user has accessed which service and same validate as we have 
  done in case of user.

### IAM - Credential
- We can download the credential report from IAM > Credential report > download credential report
- In that we have all the details of User like ID, creation time, password, has access key or not, when last access key used, MFA activated 
  or not, last when password changed, etc.
- So as a AWS admin if i want to mail some users which has not enabled the MFA so i can find the details from report And also find the many 
  more details as needed.

***
# Introduction to Amazon Simple Storage Service (S3) 
- S3 is used to store the data and we can store infinite data in AWS.
- This is an important service to learn.
- We can use this service as a storage or a backup.
- S3 provides high reliability and faster transfer.
- We can also host the static website on S3
- AWS will charge for the storage we have used and will also charge if we are sending the data outside and number of request we are getting 
  as by sending data outside and getting request AWS network will be used.
- To store the data in S3 we need to create one folder and it will be called bucket in s3.
- While creating the bucket AWs will ask for its name and we have to give the unique which is not created not in region but not created 
  globally.

***
## Create First S3 Bucket
- To create the bucket simply go to the Amazon S3 > Bucket > Create a bucket
- For now, we simply go with the default setting which we learn later, as of now we will just create the bucket.
- Now need to provide a unique name for the bucket which was not used globally (See rules on this link - 
   https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- Then keep all the settings as it is and click on Create a bucket.
- Now we have Buckcet created so we can put any files into this bucket and in S3 it is known as an object.
- We can upload the files/folder simply going into the bucket > object > click on upload
- Now you can upload the files/folder by clicking on add file/add a folder or directly drag and drop and then click on the upload.
- Now we have added one object in the bucket to open and select the object and you can see there is an option to open the file
- When you go into that object you can see the object URL and when you try to open the object with URL you will get an error
- We will see further how to resolve this issue and make your object public so whoever wants can access it with the URL, see the next topic.

***
## Public your Bucket Object | Policy Generator | Allow Object to Public
- Now to make that object publically available do the following steps.
- Simply go to the path S3 > Bucket > Go into created bucket > select the object > Permission 
- Now Edit into Block Public Access > uncheck all public access > click on the Save Changes
- Now in bucker policy need to write the bucket policy but if you don't know how to write then click on edit and before edit copy the ARN
- click on policy generator > Select policy type 'S3 bucket policy' > select allow in effect > In principle we need to mention whom we are allowing, as 
  we are allowing to everyone mention * > Select Action 'Get Object' > Paste the ARN which we have copied > Click on Add statement > Generate Policy
- Copy that policy and paste it into Bucket policy.
- Click on save but we will get an error as we have not mentioned the resource, so in policy, you can see the resource line in that after arn complete 
  add/* it means we are allowing for all the resources.
- now click on save and try to access the object from URL.
- Now add another object and try to access it with URL and it is successfully accessed

***
## S3 Object Properties
- When you go into the object you will find the different properties of the object.
- Such as Owner, S3 URL, AWS region, ARN, Last Modified, Size, Entity Tag (will learn later), Type, Object URL, Key (means Image name)
- In this section, we will see only some basic properties, others will learn on next upcoming topics.
- The above mentioned properties you can easily get the work from the name of the property.
- Another is Tag, It is used when we want to configure some objects that will be deleted after 7 days so we can use the tag as a filter like deleting all 
  the objects after 7 days which has the tag temporarily. We can give the tag while uploading the object
- Metadata, - When you upload any object there will be metadata always with that object. Users can also able to add metadata and while you add metadata 
  it will give two options system-defined metadata and user-defined metadata. You can also add the metadata while uploading the object.
- Now we will upload one more object with tag and metadata, now check its key name it is the name of an object.
- Now click on 'Add Folder' and add the folder name test, you can keep any name.
- Now under that upload the same object and check its key it is 'test/object_name'.
- Now if we create another folder under test as chirag and then upload the same image then its key will be test/chirag/object_name
- Now take note that there is not any folder structure in S3 but its GUI is designed as its giving folder option but we can call it prefix of the object.
- For example, if we have added an object under test and then upload any object in that then this test is the prefix of that object.
- Same as if we have added a sub-folder under test say folder name chirag and now uploaded object in that then test/chirag will be prefix of that object.

***
## S3 Versioning - What is Versioning - Prevent a Object from Deletion
###  Now why we need  versioning ?
- Suppose you have uploaded one file name 1.txt in S3, then after some day with modification in same file you have uploaded it again with same name. So 
  the older file will be replaced with the new file. Again you didi the same thing after some days.
- Now after some days i want the file which we have uploaded secondtime but as our older files got replaced with the new files we do not have that data.
- In that case Versoning comes into the picture, yes you can upload the file with some unique name but here is case of same file naming.
- So to prevent an object to get replaced with the new one we need to do the versioning.

### What is versioning ?
- there is already one file at S3 now we have done some modificaation in that file meanse it is newer like for example we have added some extra features 
  so it is the new version of file.
- So in that case we need to maintain the versions like in which version we have released which features.
- Like the first file we have released with 1.0, then a new file with new features we have released with 2.0, and so on. So 1.0, and 2.0 are the 
  different versions of the same file.

### How to enable the version in AWS S3?
- We can enable the version on the bucket level not on the object or folder level.
- We can enable it while creating the bucker or also later on by edit the permission of the bucket.
- Once you enable the bucket versioning you can see one toggle 'Show Version' which is by default in desable mode.
- Now upload the 2,3 objects with the same name.
- once you upload and refresh the page you can see only 1 latest object but once you click on the show version and make it enable you can see all the 
  versions of that object and each has separate version ID.
- Now one question as we have uploaded all the objects with the same name so its key will same but AWs is a working key with version ID and the version 
  ID will be unique for all.
- Remember one thing you do not charge for the latest object but as it is storing all your older files too so AWS wil charge you accordingly.
- One more thing to remember is versioning is only available for those objects which are uploaded after the version is enabled before that whose files 
  are uploaded for that versions are not available.
- Now disable the 'show version' and delete one file so you can see that file is now not showing in the bucket.
- But there is one more feature is there in versioning that you can retrieve the deleted file.
- once you delete the file click on 'show version' and enable that toggle.
- Now you can see your files are there just one delete marker above that files hence you are not able to see that file in bucket list withot 'show 
  version' enable.
- Now to retrieve this file select the delete marker and delete it permanently.
- So again your object becomes available in the bucket list without 'show version' enable.
- Now if you want to delete the files permanently then enable the 'show version' and select the files and delete it permanently.
- Now one more thing to remember that once the version is enabled you cannot disable it instead of disable you just suspend it.
- Once you suspend the versioning the file which are uploaded before suspension has their version as it is and its feature but for the objects you will 
  upload after suspension there are no versions available for those objects and once you delete the objects which are uploaded before the version enable 
  and after version suspension, they will directly get deleted permanently.

***
## Host Static Website in S3
- Here we can only host the website which is static and not doing any data processing at the server side.
- create one bucket and while creating bucket un-check the block public access.
- Once done upload one index.html file in that bucket, also we have only removed the blockage from public access but we also need to 
  generate the policy so generate the same policy which we have done earlier.
-  Now we need to enable the 'Static Web site hosting' Property so in bucket > properties > at last you can see Static Web site hosting
- Click on the edit > Enable static web site hosting > Hosting type 'Host a static website' > Index document - Here we need to mention by 
  default which page should open when anyone enters your URL > then click on save changes.
- Now again go down to static web site hosting, there you can see one URL is generated so copy that URL and try to access it.
- Its working fine and as you we have not entered the our html file name even though it is working fine because we have mentioned that which 
  page need to open when we access the static URL while configuring the Static Web site hosting. If use use that URL with /index.html it 
  will be working same.
- Now what if someone has entered the page which is not available in the bucket then it will give an error '404 Not Found' but we want to 
  show out custom error page instead of default error page.
- Upload one custom error page in the bucket
- So to so go again into bucket properties > edit 'static web site hosting' > Error document - here enter custom error page and click on 
  save changes.
- Now if you access any incorrect page it will take you to the custom error page which we have configured.

***
## How to Redirect in S3 Static Website From one to another
- Problem statement:
   - Suppose for example if someone is requesting URL www.facebook.com then the user will be redirected to the facebook.com
   - Now same you want to do with your static website then how to do that we will see in this topic.
- Now to do that you need to create 2 buckets one with your_website_name and other with www.your_website_name, for example my website name 
  is 'chirag-static-website' so i will create 2 buckets one with 'chirag-static-website' and other with 'www.chirag-static-website'
- In bucket name 'chirag-static-website' upload your website file and host the as we have done in above topic.
- In bucker name 'www.chirag-static-website' go to the property and in edit 'static web site hosting' in that enable static web site hosting then in hosting type select Redirect requests for an object > in host name need to provide host name from URL generated in 'chirag-static-website'. so our URL is 'http://chirag-static-website.s3-website.ap-south-1.amazonaws.com/' so we need to remove '/' from last and 'http://' from first and then only host name which is 'chirag-static-website.s3-website.ap-south-1.amazonaws.com' need to provide.
- Then click on save changes.
- Now try to access website with 'www.chirag-static-website.s3-website.ap-south-1.amazonaws.com' then it will redirect you to the 'chirag-static-website.s3-website.ap-south-1.amazonaws.com'

***
## How to Change Prefix in Static Website S3
- Problem Statement:
   - Now in bucket chirag-static-website create one folder name 'chirag' and in that folder upload one image say 1.png.
   - Now try to access that image as your-static-URL/chirag/1.jpg and it is working fine.
   - Now what if someone try to access as 'your-static-URL/chi/1.jpg' then it will not work.
   - So we will see How to Change Prefix in Static Website S3 in this topic like from chi to chirag
- Go into your bucket where you have crated the folder
- Go to Properties > static web site hosting > edit > write redirection rules (URL of redirectional rules - 
   https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-to- page-redirect.html#redirect-requests-object-metadata)
- There we found one code example to change the key which is as below :
     [
      {
          "Condition": {
              "KeyPrefixEquals": "chi/"
          },
          "Redirect": {
              "ReplaceKeyPrefixWith": "chirag/"
          }
      }
    ]
- Here we only need to mention the prefix we need to redirect.
- So by using this we can redirect so many things as per our requirements like Redirect after renaming a key prefix, Redirect requests for a 
  deleted folder to a page, Redirect for an HTTP error, etc.

***
## S3 Accelerated Transfer, How to Enable? How to Use Accelerated Transfer?
- Create one bucket but make sure there will be no '.' in the bucket name.
- Amazon S3 Transfer Acceleration can speed up content transfers to and from Amazon S3 by as much as 50-500% for long-distance transfer of 
  larger objects.
- Customers who have either web or mobile applications with widespread users or applications hosted far away from their S3 bucket can be 
  experience long and variable upload and download speeds over the Internet.
- 3 Transfer Acceleration (S3TA) reduces the variability in Internet routing, congestion and speeds that can affect transfers, and logically 
  shortens the distance to S3 for remote applications.
- S3TA improves transfer performance by routing traffic through Amazon CloudFront’s globally distributed Edge Locations and over AWS 
  backbone networks, and by using network protocol optimizations. 
- You can turn on S3TA with a few clicks in the S3 console.
- To enable the S3TA go into bucket > property > transfer acceleration > edit > enable, once you enable you will get one end-point URL and 
  by using which you can experience the transfer acceleration.
- We cannot use the Transfer Acceleration in console for that we can use the SDKs and aws CLI.
- How to do it with AWS CLI:
   - Create one IAM user with access key
   - login with that access key in AWS CLI
   - Run below commands to upload files without TA and with TA
     1. aws s3 ls   -- to list the bucket in that region
     2. aws s3 cp 1.jpg s3://chirag-bbucket   -- To upload file without TA 
     3. same you can verify in the bucket on the console
     4. To do with TA we need to set the addressing style to virtual
     5. aws configure set s3.addressing_style virtual     -- To set the virtual addressing style
     6. aws s3 cp 1.jpg s3://chirag-bbucket --endpoint-url  https://s3-accelerate.amazonaws.com    -- to upload with TA
     7. Here note that we need to pass the URL as https://s3-accelerate.amazonaws.com and we go the URL "chirag-bbucket.s3- 
        accelerate.amazonaws.com" but we removed the bucket name as we are already mentioning the bucket and replacing it with https://
- Once TA got enabled we can verify the speed difference on the below URL
   https://s3-accelerate-speedtest.s3-accelerate.amazonaws.com/en/accelerate-speed-comparsion.html
- for some transfers, we also get a slow speed
***
## Same/Cross Region Replication - What is SRR/CRR - Use of SRR/CRR?
- when we create any bucket we are selecting the region, then you are just uploading the object but AWS by default making it replicas on other 
  availability zones so if is their any effect on any one availability zone even though your image will be safe and will be highly available even though 
  we have not enabled any replicas.
- Now suppose you want that object will be replicated in the region then it might be the same region or cross-region if it is in the same region it will 
  be called same-region replication (SRR) and if it another region then it will be called cross-region replication (CRR).

### Why do we need SRR/CRR
- Now as we copy these objects in another region then in that region it is also available for the other 3 availability zones by default so what we need 
  to make this many replicas.
- So the answer is some companies have customers from different regions or countries so if they copy the data in different regions so it will be highly 
  available for their customer, data transfer is also sped up.
- Some companies want objects to be available after 500 km.
- Some times 

### How to achieve SRR/CRR?
- We will see SRR
- For this first, we need to create 2 buckets one is the main bucket, and the other will replica bucket.
- To enable the replicas versioning should be enabled of both the buckets.
- now go into the main bucket > management
- Now will get understanding of each field
  1. Enter the rule name
  2. Status: It should be enable once it created
  3. Source bucket will our main bucket by default
  4. Rule Scope:
     - Now here we have two option: 1. Limit the scope of this rule using one or more filter, and 2. Apply to all objects in the bucket
     - when you select the first option it will ask you to add more filters and in that filter you need to add prefix or say folder name so object which 
       are uploaded under that folder/prefix that only be replicated.
     - An as per second object, it works the same its name means all the objects under that bucket will be replicated.
     - In our case we will choose 2nd option.
  5. Destination:
     - Here we got 2 options again: 1. Choose a bucket in this account, and 2. Specify a bucket in another account
     - So when we chose the first option we need to provide the bucket name only in which we need to make the replication as the account is same
     - And when we chose the second option We need to provide the account ID of that account and its bucket name on which we need to make replicas and we 
       also make destination bucket owner means the objects in the source bucket will be owned by the destination bucket owner.
     - In our case we will chose the 1st option.
   6. Now in IAM role we can choose from existing IAM role/create new role or we can directly enter the ARN of IAM role.
   7. Encryption:
      - Sometime we want to keep the data with 2 different algorithm at two different places in that case we can enable this option.
      - In our case we will keep it disable
   8. Now destination storage class and Additional replicas option keep as it is and click on the save.
   9. When you clicked on the save there will be one prompt that will ask for if you want to make replicas of existing objects or not. if we choose yes 
      then we need to run the Batch Operation job once to make the replicas. So in our case we will choose no and click on the submit.
- Now our replication rule is configured successfully. Upload one object in main bucket and check if it is getting replicated in replica bucket or not.
- As we have checked its replicated now check version ID of image in main bucket and replica bucket it is the same so when you replica your object its 
  version id also get replicated.
- Now disable the versioning and delete the object and check in replica bucket if it also got deleted or not. So when we check in replica bucket it is 
  not get deleted as we have configured replicas on delete.
- To do so go into main bucket > Management > edit rule > Additional replicas option > check the box Delete marker replication > click on save.
- As we have learn in versioning that if we disable the versioning and then delete any object in actual it is not deleted just delete marker came on that 
  object so now enable the versioning and remove the delete marker and then again disable the versioning and now delete the device and then check-in 
  replica bucket there is also a delete marker get replicated.

***
## Configure Logging in S3 Bucket
- Now we want that logs like which user has done what activity like uploading the object, accessing the object, removing the object, which object 
  accessed more, etc.
- We can see all these logs by configuring the logging and we can download the report of these logs.
- To do this we need to create 2 buckets one for storing logs and one for storing the object and make sure both buckets should be in the same region.
- Now we have a question we can also able store the logs in the same bucket so why we created 2 buckets its because if we store the logs in the same 
  bucket then if we upload the image it creates the logs and as the log creates it also one activity so it again updates the log and this loop will be 
  continued and as log size increased we need to pay more.
- So always remember one thing that instead of storing the logs in the same bucket always use a different bucket to store the logs of all the buckets.
- Now we have created the 2 buckets, go into the main bucket > properties > server access logging > Enable > provide the target bucket in which we want 
  to store the logs > save changes.
- Now upload some objects in the main bucket and then check in log buckets whether logs are created or not.
- Usually, it will take time to generate the logs, and once the log is generated open the logs and check. you can download these log files and also send 
  them to various log tools for log analysis.

***
## AWS S3 - Storage Classes - Standard - Infrequent - Glacier
- S3 storage provides high availability and durability.
- High availability means it will available any time anywhere we want and its ratio is 99.9999%.
- High durability means our objects will never be removed or lost from S3 storage.

 ![s3_storage_classes](https://github.com/007chiragshah/AWS/assets/131476637/3c5dcfda-110a-45d5-9b09-effc9f8df3dd)

- There are 7 storage classes in S3, we will see the definition of each class:
  1. S3 Standard: 
                 - This class is selected by default. This class is used when we need to access the objects frequently means if we have updated some 
                   objects we are accessing them 5 times in a day or 2-3 days. 
                 - Its availability and durability ratio is 99.9%
                 - The First-byte latency is millisecond. It does not have any minimum charges means there is not any terms that you have to keep at 
                   leasest 100 kb or something.
                 - There is not any charge for minimum storage like you have to keep the object at least for these much of days.
                 - Available Availability zones are >= 3
                 - There is not any retrieval charge.
                 - In this storage charge will be high.
  2. S3 Intelligent Tiering:
                 - This storage is used when you don't know whether the user is going to access the objects frequently or not means sometimes they will 
                   access some objects frequently and some objects they will not access frequently in such cases you can use this storage.
                 - Its availability ratio is 99.9% and its durability ratio is 99%
                 - The First-byte latency is millisecond. It does not have any minimum charges means there are not any terms that you have to keep at 
                   leasest 100 kb or something.
                 - There is not any charge for minimum storage like you have to keep the object at least for these much of days.
                 - Available Availability zones are >= 3
                 - There is not any retrieval charge.
                 - In this storage charge will be as per customer usage of objects hence it is called intelligent tier.
  3. S3 Standard-IA:
                 - This storage means s3 standard infrequently access. So when you have knowledge that the user will go to use objects less frequently 
                   then you can use this storage type.
                 - Its availability ratio is 99.9% and its durability ratio is 99%
                 - The First-byte latency is millisecond. It does have minimum charges of 128kb means even though you will upload the object of 1kb it 
                   will charge for 128kb.
                 - In this, you have to keep objects at least for 30 days means if you will keep objects for at least 1 day even though you will be 
                   charged for 30 days.
                 - Available Availability zones are >= 3
                 - There is a per GB retrieval charge.
                 - In this storage charge will be less compared to the first 2 classes.
  4. S3 One Zone-IA:
                 - This storage means s3 standard infrequently access. So when you have knowledge that the user will go to use objects less frequently 
                   then you can use this storage type.
                 - Its availability ratio is 99.5% and its durability ratio is 99%
                 - The First-byte latency is millisecond. It does have minimum charges of 128kb means even though you will upload the object of 1kb it 
                   will charge for 128kb.
                 - In this, you have to keep objects at least for 30 days means if you will keep objects for at least 1 day even though you will be 
                   charged for 30 days.
                 - Available Availability zone is only one hence its availability ratio is less compared to other classes
                 - There is a per GB retrieval charge.
                 - In this storage charge will be less compared to the first 2 classes.
                 - It is almost the same as S3 Standard -IA only difference is availability zone is only 1 hence availability ratio is a little bit less.
  5. S3 Glacier Instant retrieval:
                 - This is good option for storage as you will get more savings on this compared to the above classes.
                 - Its availability ratio is 99.5% and its durability ratio is 99%
                 - The First-byte latency is millisecond. It does have minimum charges of 128kb means even though you will upload the object of 1kb it 
                   will charge for 128kb.
                 - In this, you have to keep objects at least for 90 days means if you will keep objects for at least 1 day even though you will be 
                   charged for 90 days.
                 - Available Availability zones are >= 3.
                 - There is a per GB retrieval charge.
                 - In this storage charge will be less compared to the above classes.
  6. S3 Glacier Flexible retrieval:
                 - Flexible retrieval means when you want to retrieve any object it will take a minute to an hour to get retrieved means when you know 
                   that you do not need this object instance it is okay if it will be retrieved within minutes or hours.
                 - Its availability ratio is 99.99% and its durability ratio is 99.9%
                 - The First-byte latency is minutes to hours. It does not have any minimum charges means there are not any terms that you have to keep 
                   at leasest 100 kb or something.
                 - In this, you have to keep objects at least for 90 days means if you will keep objects for at least 1 day even though you will be 
                   charged for 90 days.
                 - Available Availability zones are >= 3.
                 - There is a per GB retrieval charge.
                 - In this storage charge will be less compared to the above classes.
  7. S3 Glacier Deep Archive:
                 - Deep archive means when you want to retrieve any object it will take 5 hours to 10 hours to get retrieved means when you know 
                   that you do not need this object instance it is okay if it will be retrieved within hours.
                 - Its availability ratio is 99.99% and its durability ratio is 99.9%
                 - The First-byte latency is hours. It does not have any minimum charges means there is not any terms that you have to keep at 
                   leasest 100 kb or something.
                 - In this, you have to keep objects at least for 90 days means if you will keep objects for at least 1 day even though you will be 
                   charged for 90 days.
                 - Available Availability zones are >= 3.
                 - There is a per GB retrieval charge.
                 - In this storage charge will be less compared to the above classes.

***
##  AWS S3 - Storage Classes - Configure Storage Class 
- Take note that you cannot define the storage class at bucket-level creation, you can define storage classes while uploading the object.
- Create one bucket.
- add the objects which you want to upload and before the click on upload at last you can see the storage classes from that you can choose the storage 
  class as per your object requirement.
- Then click on the upload.
- Once the image got uploaded in the bucket you can see the storage class of that object in the storage class field.

## Simplify Data Lifecycle Management with AWS S3
- Problem Statement:
   - Let's take one example of a movie, say we have uploaded a new release movie on our website. As currently it is a new movie so it will get accessed frequently but as time passes movie gets older and access get in frequent so now what to do?
   - So we need that type of configuration, after some days we can change its storage class to IA then Glacier and after some days we can delete the movie.
   - So to do so we need to configure the life cycle rule and this rule will be configured on the bucket level.
   - Let's see how it will be done.

- We need to follow the below steps to configure the life cycle rules:
  1. Give the name of your life cycle rule.
  2. Choose a rule scope:
      - Here we got two options, 1. Limit the scope of this rule using one or more filters, and 2. Apply to all objects in the bucket.
      - So when we select the first option we need to provide the prefix/folder name in the filter and once we provide this name this rule applied to 
        those objects which are uploaded with these prefixes.
      - When we select the second option the rules are applied to all the objects.
      - In our case, we will select the second option.
  3. Now we need to select the lifecycle rule action
      - Let's take the understanding of that five rule action.
      1. Move current versions of objects between storage classes:
         - When we have versioning enabled then when uploading the objects with the same name has different versions, so if we want to run the rule on 
           the current version of the object we will select this option.
      2. Move noncurrent versions of objects between storage classes:
         - If we want to move the objects which have older versions then we can select this rule.
      3. Expire current versions of objects:
         - When we want to delete the objects whose version is expired.
      4. Permanently delete noncurrent versions of objects:
         - When we want to delete the object which has not the current version.
      5. Delete expired objects delete markers or incomplete multipart uploads:
         - when we want to delete the delete markers of the expired version.
  4. We can select multiple or all actions.
  5. When we select the rule action we need to configure the rule by selecting the storage class and after how many days we want the object to move 
     this object to the selected class. Take note that the storage classes dropdown are in order means at first you select the 3rd number storage class 
     then in the next action you cannot able to select the rules from the first two.
  6. Once we configure the rules we can review transition and expiration actions as seen in the below image
    
     ![life-cycle-rule](https://github.com/007chiragshah/AWS/assets/131476637/35a056b8-fb1e-4517-850a-d32caede2fac)
  
  7. Then click on the create rule and then you can able to see the rule in the bucket.

## Cost Efficiency and Performance with AWS Intelligent Tiering for S3
- We have learned S3 intelligent tier storage will move our object in different storage classes based on the object access but it is not moving the 
  object in the last 2 classes which have retrieval times of minutes and hours because might if the user wants the object the user does not have to wait 
  for this much of time so it is moving the object within 3 classes only s3 standard, s3 standard IA and s3 one zone IA.
- But now we want that if the object is not accessible for 90 days then it will be moved to Glacier frequently retrieval or if not accessed for 120 days 
  then it will be moved to the Glacier deep archive.
- To do that go into the bucket > properties > Intelligent-Tiering Archive configurations > Create configuration.
- Now provide the name of the configuration
- Choose the configuration scope 
- Make status enable
- In the Archive rule action you can choose as per your requirement and enter the days.
- Then click on Create role.

## What is CORS and How To Enable-IT in S3 
- Cors stands for Cross-origin resource sharing.
- Suppose we have 2 static websites, and both are running in different buckets. Now we need some content from website 2.
- In this case, we can call the website-2 content from website-1 and for this, we need to do Cors configuration.
- We can do the Cors configuration by going into bucket > permissions > CORS
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/ManageCorsUsing.html   - From this URL we can take the configuration from different examples.
- We can do different case studies like blocking some website's access can do the configuration such that when we get the request from this 
  URL then do not pass any response etc.

## What is the prerequisite URL in S3?
- Suppose you have an s3 object that you want to share with the users and there is a possibility that those users are not AWS users so how do you share an object?
- You cannot public that object because if you do so then anyone can download it or use it So what you can do is you can generate the URL for that object which will be valid for a few times like an hour, 5 hours, 12 hours,  etc. and after that time no one can able to access that URL that will be called prerequisite URL.
### How to create this URL?
- Go into the bucket.
- Go into the object for which you want to generate the prerequisite URL.
- Click on the Object Action and select the option "Share with a pre-signed URL"
- Here you will get an option to select a time until the URL is accessible.
- Select Minutes or Hours as per the requirement enter the time and then click on the Create pre-signed URL.
- Copy the URL and share it with the people you want.
- Here I have selected the time as 1 minute so check after 1 minute if the URL is accessible or not?, once the time is completed you will get an error.
- Now if we are an admin then we can generate a Pre-signed URL this way and share it if someone wants to check the logs etc but if you are a developer and want to share application access with the user then you need to create the SDK respective to the application language like for python app using python sdk or for java app use java sdk etc and then create the pre-signed URL and share it with the user.

## Securing your AWS S3 data: At Rest, Server side and Client side encryption.
- When we are keeping bucket public even though we can access it with http or https, with https it will be encrypted while transition. So AWS suggested not using http api.
- So now how we can encrypt the file in S3, so first thing we can do is upload the file into the Application server or to the machine, encrypt that file, and then upload it to the S3 bucket this is called client-side encryption, same way user need to decrypt the file.
- Now second way is to do server-side encryption, in this when we upload the file on the S3 bucket it will upload with encryption and when we pulled the file we will get the file as it is.
   - How to enable this?
     - So we can enable it while creating the bucket.
     - Also enable the versioning too.
     - Then you will see an option for Default encryption which has 2 options:
        1. Server Side Encryption with Amazon S3 Managed Key(SSE-S3):
            - Here we have to do nothing as it will be encrypted and will be managed by AWS.
        2. Server-side encryption with AWS Key Management Service keys:
            - With this option, we need to choose the key that we have created with the AWS Key Management service, but here we have one issue if we 
              use this option so that while uploading or pulling the object it will hit the API to KMS and then KMS will provide the key so it will be 
              issued when we need to upload files in thousands or lacs because there will be some limitation
        3. Duel
















