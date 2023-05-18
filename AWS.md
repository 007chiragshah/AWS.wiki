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



