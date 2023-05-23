- Stickiness And Custom Page Routing in Application Load Balancer
  - What is stickiness?
    - Suppose we have 2 instances and when we made request it goes to one server and then second request goes to second server and so on.
    - Now when first request goes to one server and on that instance stickiness is on than all the other requests will also go on the same 
      server and it will not goes to second server until this server has some issue.
    - We can set the time for stickiness on like for 1h, 2h, etc. So when it come to use like if we want for some time all the request should 
      come on this server only then we can make it on for some specific time.
  - How to edit stickiness ?
    - We can enable stickiness two ways:
      1. On Target Group level
      2. In Group on instances
    1. On Target Group
    - Simply go to path: EC2 > load balancing > select application load balancer > select Listener > Action > see details > Edit
    2. In group on instance
    - Simply go to path: EC2 > load balancing > Target Group >  Attributes > Edit attributes > at last you will stickiness
   - In both the setting and working is same just on 1st it will sent all the request for specified time on one target group on which first 
     request goes and in second when the request goes to that group in that group it will go on only one server for specified time on which 
     first request is goes.
   - While enabling the stickiness on instance level it will ask to select load balancer generated cookie or application based cookie.
   - As we have made the simple application we will choose the load balancer generated cookie.
   - So when request is being sent it load balancer will generate the cookie and it will stored so when second time request comes it will 
     check on which cookie it has sent the request so it will sent on the same cookie again until that cookie is not expired.
   - Same you can see in the below image that cookie is stored and request goes only on one server until cookie time will not expired.
  - Custom Page Routing
   - As we have discussed earlier that we can do the routing based on path, HTTP header, HTTP request method, etc. So in path we can add the 
     custom path routing too.
   - Simply go to the path: EC2 > load balancing > select App load balancer > listener > select listener > action > see details > rules > 
     manage rules > click on + besides rule > insert rule
   - Here you can select the 'Path' in IF and in Then select the fixed response so you will get the error code 503 and you can return the 
     response in plain text, html, java script, json, css.
   - Here we selected path as /error and in response we have return in plain text "this is an error page" and save the rule.
   - Now try to access DNS/error it will display this error.

4. Network Load Balancer | Layer 4 Load Balancer
- In this load balancer is also same, as here also we need to create target group and need to assign the traffic to that groups.
- This load balancer is not smart as application load balancer as it does not have all the data.
- This layer has only data of port and IP so it will redirect the request to that port or IP.
- Network Load Balancers are capable of handling millions of requests per second securely while maintaining ultra-low latencies. 
- To create the network load balancer need to create the target groups and you can also create group while creating the network LB
- To create network load balancer simply go to the path: EC2 > load balancing > create load balancer > network load balancer > create
- Now follow the below steps to configure and create load balancer
  1. Give the name of load balancer.
  2. Keep scheme and IP address type as it is
  3. Keep Network mapping as it is and select all the zones in mapping
  4. In listener we can add different ports and based on that we can redirect the request to target group but in this case we keep only one 
     listener TCP with port 80.
  5. Create the target group as we have created in application load
  6. then select the target group which is created.
  7. Create load balancer.
- Once it done you can see in target group > targets are showing as unhealthy as because we have used the CLB security group role 
  in all the instances so need to remove that rule and update the rule for HTTP to access it from anywhere.
- Once all instances come in healthy state try to access load balancer with its DNS
- We can see that by refreshing multiple times it is sending the request on the same instance.
- 