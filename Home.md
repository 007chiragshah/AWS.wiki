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
 