## Traditional vs Cloud Computiing

### Traditional
- Suppose we have to make one website and for that, we need to rent or buy one server then we need storage for that server so generally in earlier days people are renting or bought a garage for storing the server and also we need to keep space of that server very cold so need to place AC. 
- So the cost of infra becomes around 1 lakh and also need to hire one person who will maintain this server as our server need to run 24x7 so need to pay that labor cost also if after the sometimes hard disk is damaged or corrupted then need to change it then also need to keep the backup of that server in another storage etc it will increase your maintenance cost and at one moment it will become higher then the infra cost.
- This is the cost before the development. Now you have developed you application launch it and while you are buying infra you thought there will 5k-6k users who will come and use this app but users only came near 1k so the cost which you have invested is west On the other hand, if users come more than 5k-6k like around 10k so this will increase the load on the server as it will more compare to server capacity in such case server will start performing low or also got hang so in this you need to invest more as per you current load and it is also not guaranteed that this amount of users will stay permanently so in such cases maintaining the load becomes very difficult.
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


***
## Cloud computing service models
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

### Access of instance 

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


