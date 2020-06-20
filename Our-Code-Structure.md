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
This is code than runs strictly in the "backend." In this project, all of the code is found in [`api/routes`](https://github.com/SCE-Development/Core-v4/tree/dev/api/routes)

## MongoDB
- MongoDB models for our data is located in [`api/models`](https://github.com/SCE-Development/Core-v4/tree/dev/api/models)
- These models are imported at the top of API Endpoint files and are used to search, add, edit and delete data in MongoDB.

## API Endpoints
- API endpoints can be found in [`api/routes`](https://github.com/SCE-Development/Core-v4/tree/dev/api/routes)
- These endpoints receive HTTP requests from the User, made from functions in the [`src/APIFunctions`](https://github.com/SCE-Development/Core-v4/tree/dev/src/APIFunctions) directory.

# RPC Server
To connect other peripherals to our website such as the printer and LED sign we make use of a separate repository, [`jerrylee17/printingRPC`](https://github.com/jerrylee17/printingRPC). The server that manages print jobs and messages to the sign is written in Python and uses RPCs to communicate with our web server. To read more about how they work in detail, consider checking out [How Printing Works](https://github.com/SCE-Development/Core-v4/wiki/How-Printing-Works) and [How Writing to the LED Sign Works](https://github.com/SCE-Development/Core-v4/wiki/How-Writing-to-the-LED-Sign-Works) in this wiki.

## Example Workflow
1. Write an API Endpoint.
2. Create a function that can call on this endpoint located in `src/APIFunctions`.
3. You can now import this function in your React component and call on it.