Welcome to the Developing-Serverless wiki!

<img width="459" alt="image" src="https://user-images.githubusercontent.com/78783675/177029549-43d721ae-8496-4e67-a526-16c7fe57e4b1.png">

<img width="793" alt="image" src="https://user-images.githubusercontent.com/78783675/177029572-a496dc86-7b6c-40f3-a10c-2a3ae6f8138e.png">

<img width="437" alt="image" src="https://user-images.githubusercontent.com/78783675/177029584-5259944e-2a9e-4655-83cf-55341c1c3e0f.png">



### Choosing between REST APIs and HTTP APIs
https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html

### IAM Authorizer:
Usually it is used by an application that is running on a server that wants to make a call to API GW. We use the API GW SDK to create a Sig4 request to the API GW endpoint (regular AWS SDK is used to manage the API GW, like create or update it, but not for invoking the API GW endpoint). We assign a role to the server that is making call and use API GW SDK to sign the request. The role has permissions if it can call specific method of API GW in a stage.

<img width="660" alt="image" src="https://user-images.githubusercontent.com/78783675/177067269-d775ed51-d082-4dd6-bc09-75c567d80d19.png">