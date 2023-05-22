- Create the load balancer

- Go into Load balance > create Load balancer > Classic load balancer > create
- Need to fill the information in step-1 as below

Step 1: Define Load Balancer

  1. Provide the name of loadbalancer
  2. Leave it as it is
  3. Create an internal load balancer -- This means if you select this then you cannot access this load balancer from the public ip and only 
                                         from system or client which is in your network can access it. So in this case donot check it
  4 & 5 leave as it is
  6. Need to configure the from which port request will come (left side) then on which port of intance it will transfer (right side)

- Step 2: Assign Security Groups 
  - Need to create the security group. We can select from the existing grop or we can create the new.
  - Here we will create the new security group

- Step 3: Configure Security Settings is just the mesage to make our LB more secure with https as we have used http in security group
  "Improve your load balancer’s security. Your load balancer is not using any secure listener.
If your traffic to the load balancer needs to be secure, use either the HTTPS or the SSL protocol for your front-end connection. You can go back to the first step to add/configure secure listeners under Basic Configuration section. You can also continue with current settings."

- Step 4: Configure Health Check
  - It means that when any server of load balance then we wish that our load balancer will not sent the request to that server and only sent on the healthy server, so we can achieve that in this step.
  - Remember that if we are making any app then we have to create one web page or rest API in our app that will help us to check to check whether our app is alive or not by making request to web page and if we are getting response 200 means app is alive and we can access that
  - In this case we will access index.html page to check the server health and also will ping on port 80
 
  - Advance Detail
    1. Response Timeout - Means when load balancer made the request to check server health then it will wait for the time we have provided suppose 5 sec then it will wait till 5 sec and if we didnot get response within that time it will consider that it is failed (Time to wait when receiving a response from the health check (2 sec - 60 sec).)
    2. Interval - Amount of time between health checks (5 sec - 300 sec).
    3. Unhealthy threshold  - Number of consecutive health check failures before declaring an EC2 instance unhealthy.
    4. Healthy Threshold - Number of consecutive health check successes before declaring an EC2 instance healthy.

- Step 5: Add EC2 Instances
  - In this we need to select the instance we want to add to the loadbalancer
  - In CLB cross zone load balancing is by default enabled and it means Cross-zone load balancing distributes traffic evenly across all t 
           targets in the Availability Zones enabled for the load balancer.

- Step 6: Add Tags
   Add the tag 


Review and create
create

- Once it done go into the load balancer and we can see that our load balancer is created.
- Now we can access the load balance by using DNS given in description
- Now once we run that in UrL we can get the different response from different server everytime when we refresh the page. It means our LB is destributing the traffic to different servers.

- Now there is one problem that we can also able to access the our app with it's IP but when we have configured the load balancer then this things should not be happen

- So to avoid this we need to remove the http rule from the security group for all 3 instance and instead of this we need to add the rule  for HTTP port and in source we need to select the security group that we have created in the load balancer.

- First remove http from all group and then add Classic load balancer's security group in one instance only and then try to access loadbalancer and refresh the page then you can see we are getting response only from 1 server as our 2 server's are out of service.
- This prove that we are getting high availability means as our other 2 server's are not reachable then our load balancer not sending the traffic to those servers.
- Now made the same changes in other 2 servers in security group
- We can add/remove instance from load balance by simply going load balancer > select the load balancer > Instances > edit instance
- Remember AWS load balance always provide load balancing, high availability, fault tolerance
- Our classic load balancer will work on application layer and as well on transport layer.


## Delete Classic Load Balancer
simply go into EC2 > load balancer > select the load balancer > Action > delete.


