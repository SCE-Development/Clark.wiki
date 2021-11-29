# Architecture Diagram
[![sce-architecture](https://media.discordapp.net/attachments/622584718898102272/717423391224889415/SCE_Website_Architecture_2.png?width=954&height=666)](https://media.discordapp.net/attachments/622584718898102272/717423391224889415/SCE_Website_Architecture_2.png)

# User
This is code than runs strictly on the browser. In this project, all of the code is found in [`src/`](https://github.com/SCE-Development/Core-v4/tree/dev/src)

## React Components
- Anything that has it's own webpage can be found in [`src/Pages/`](https://github.com/SCE-Development/Core-v4/tree/dev/src/Pages)
- Anything that is used across webpages can be found in [`src/Components/`](https://github.com/SCE-Development/Core-v4/tree/dev/src/Components)

## Connecting React Components to the Backend
- React components call on functions defined in [`src/APIFunctions`](https://github.com/SCE-Development/Core-v4/tree/dev/src/APIFunctions) which then send requests to the API endpoints.
- This abstracts `axios` POST and GET requests
- Below is an example of how our code for our Event service is structured.
![Browser-Code](https://user-images.githubusercontent.com/36345325/82760162-a107db00-9da6-11ea-907e-bec5cba4f969.png)

# SCE Web Server
This is code than runs strictly in the "backend." We can see that the Web Server is spread accross the diagram, which represents our microservices.

## Cloud API Server
This service is responsible for interacting with Google Cloud APIs. The code for this server can be found in [`api/mailer/`](https://github.com/SCE-Development/Core-v4/tree/dev/api/mailer/). [`api/cloud_api/routes/mailer.js`](https://github.com/SCE-Development/Core-v4/blob/dev/api/cloud_api/routes/Mailer.js) holds the Express.js endpoints to this microservice and [`api/cloud_api/util/SceGoogleApiHandler.js`](https://github.com/SCE-Development/Core-v4/blob/dev/api/cloud_api/util/SceGoogleApiHandler.js) is a class responsible for handling tokens from Google and invoking cloud services.

## Logging Server
This microservice interacts with all of the other microservices to store error information. The Express endpoints for this service can be found in [`api/logging_api`](https://github.com/SCE-Development/Core-v4/tree/dev/api/logging_api). We also store information related to sign messages and to call on this service from other services, [`api/main_endpoints/util/logging-helpers.js`](https://github.com/SCE-Development/Core-v4/blob/dev/api/main_endpoints/util/logging-helpers.js) is used.

In the future the logging server when given a more serious error should send an email via the Email server to alert officers of something breaking. Furthermore, printing analytics will be stored using this service to help us understand the usage of our printers.

## Main Endpoint Server
This service contains the majority of our backend code. This includes member, officer, event and 3D print request management. The Express endpoints for this service can be found in 
[`api/main_endpoints/`](https://github.com/SCE-Development/Core-v4/tree/dev/api/main_endpoints/).

## RPC Client Server
For information on this, please check out the SCE-RPC wiki [code structure page](https://github.com/SCE-Development/SCE-RPC/wiki).

## MongoDB
- MongoDB models for our data is located in [`api/models`](https://github.com/SCE-Development/Core-v4/tree/dev/api/models)
- These models are imported at the top of API Endpoint files and are used to search, add, edit and delete data in MongoDB.

## API Endpoints
- API endpoints can be found in [`api/`](https://github.com/SCE-Development/Core-v4/tree/dev/api/)
- These endpoints receive HTTP requests from the User, made from functions in the [`src/APIFunctions`](https://github.com/SCE-Development/Core-v4/tree/dev/src/APIFunctions) directory.

# RPC Server
For information on this, please check out the SCE-RPC wiki [code structure page](https://github.com/SCE-Development/SCE-RPC/wiki).

## Example Workflow
1. Write an API Endpoint.
2. Create a function that can call on this endpoint located in `src/APIFunctions`.
3. You can now import this function in your React component and call on it.