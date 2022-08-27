Welcome to the Developing-Serverless wiki!

### The mindmaps:
[Link to mindmaps](https://www.xmind.net/m/cqrysY)

> Polyglot Persistence:
https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-data-persistence/modernization-data-persistence.pdf



![image](https://user-images.githubusercontent.com/78783675/178648502-0e3f1887-bc43-4dc2-bc2c-13b2cd3e81e8.png)

> Event Driven Design:

<img width="550" alt="image" src="https://user-images.githubusercontent.com/78783675/187042468-fc251051-2a30-45f2-af70-a395e9f7b48e.png">

> Comparing Lambda invocation methods:
https://docs.aws.amazon.com/lambda/latest/operatorguide/invocation-modes.html

<img width="999" alt="image" src="https://user-images.githubusercontent.com/78783675/187043342-ebfbb2e3-9607-4515-87c4-7faf8a637534.png">


> Choosing between REST APIs and HTTP APIs
https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html





> Using AWS SAM (3 steps)
https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started-hello-world.html


> [SAM CLI workflow](https://www.sqlshack.com/getting-started-with-the-aws-sam-cli/)
<img width="678" alt="image" src="https://user-images.githubusercontent.com/78783675/178756397-6ffb30b3-4025-4997-a220-d7eedd3a5c6b.png">


## Lambda function invocation patterns:


<img width="452" alt="image" src="https://user-images.githubusercontent.com/78783675/179115923-418dc6b7-be57-430c-8492-faf8c052b95b.png">
<img width="793" alt="image" src="https://user-images.githubusercontent.com/78783675/177029572-a496dc86-7b6c-40f3-a10c-2a3ae6f8138e.png">

<img width="437" alt="image" src="https://user-images.githubusercontent.com/78783675/177029584-5259944e-2a9e-4655-83cf-55341c1c3e0f.png">





## API GW Authorizers:

### IAM Authorizer:
Usually it is used by an application that is running on a server that wants to make a call to API GW. We use the API GW SDK to create a Sig4 request to the API GW endpoint (regular AWS SDK is used to manage the API GW, like create or update it, but not for invoking the API GW endpoint). We assign a role to the server that is making call and use API GW SDK to sign the request. The role has permissions if it can call specific method of API GW in a stage.

<img width="660" alt="image" src="https://user-images.githubusercontent.com/78783675/177067269-d775ed51-d082-4dd6-bc09-75c567d80d19.png">

### Cognito User Pool Authorizer:

> This is the flow that the user authenticates with Cognito User Pool:


<img width="536" alt="image" src="https://user-images.githubusercontent.com/78783675/177069222-e5e9bba9-8663-4965-8427-d7d73ba3cde9.png">


> This is the flow that the user authenticates with 3rd part IdPs and then exchange that with CUP. Please consider that in the following flow, the CUP can directly federate to 3rd parties but I show the harder path in the following flow: 


![image](https://user-images.githubusercontent.com/78783675/177075496-007174fb-b972-403f-9165-0dad71e51a51.png)

**NOTE:** In the above flow, when CUP gets the user info, it can apply to **scoping** or **IAM policy** to the user for authorization. That is the reason we let CUP to interfere the flow to be able to "authorize" the user that has been authenticated with 3rd part.


> This is the flow to use CIP to get AWS Credentials to access AWS services. We can use any 3rd party to authenticate the user or Cognito CUP. Then we exchange that with AWS Credentials. We can use that AWS credential to authenticate with any AWS services, including API GW. In this case, since we pass the access key and secret key to API GW, we should use IAM Authorizer in API GW to authz the request.

![image](https://user-images.githubusercontent.com/78783675/177075722-2e601bea-182d-4773-b83a-747de567e6a4.png)

**NOTE:** As you see in the two above diagrams, we can authenticate the user with CUP or 3rd party and in both cases, we can authenticate the user with API GW. Which one to use? The answer is if you want to send some user information to the backend server, it is better we integrate the API GW with the CUP. On the other hand, if you need to integrate with any AWS service, using CIP is the option. 

### Lambda Authorizer:
Every time a new request hits the API GW, a piece of code in the Lambda function is executed. 

<img width="698" alt="image" src="https://user-images.githubusercontent.com/78783675/177068832-a0917259-d9d2-4f18-99a2-6f486a347b8c.png">


1- The user sends the request to API GW with some parameters like token, user name, password, etc

2- The API GW validates the format of the request before sending to Lambda Authorization

3- The request is sent to Lambda for authorization. Lambda can contact any 3rd party for authentication and authorization

4- Lambda returns a principal and a policy. The principal identifies this user uniquely

5- The policy is evaluated and it can be cached as well

6- If the requested is allowed, the backend is accessed

