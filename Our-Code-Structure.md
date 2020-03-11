# Architecture Diagram
[![sce-architecture](https://lh3.googleusercontent.com/d/1hQVKZF05u59gwPS6oHOnUAOQyM8hHgc8=s2800)](https://drive.google.com/file/d/1hQVKZF05u59gwPS6oHOnUAOQyM8hHgc8/view?usp=sharing)

# User

## React Components
- Anything that has it's own webpage can be found in [`src/Pages/`](https://github.com/SCE-Development/Core-v4/tree/dev/src/Pages)
- Anything that is used across webpages can be found in [`src/Components/`](https://github.com/SCE-Development/Core-v4/tree/dev/src/Components)

## Connecting React Components to the Backend
- React components call on functions defined in [`src/APIFunctions`](https://github.com/SCE-Development/Core-v4/tree/dev/src/APIFunctions) which then send requests to the API endpoints.
- This abstracts `axios` POST and GET requests

# SCE Web Server

## MongoDB
- MongoDB models for our data is located in [`api/models`](https://github.com/SCE-Development/Core-v4/tree/dev/api/models)

## API Endpoints
- API endpoints can be found in [`api/routes`](https://github.com/SCE-Development/Core-v4/tree/dev/api/routes)

# RPC Server

## Example Workflow
1. Write an API Endpoint.
2. Create a function that can call on this endpoint located in `src/APIFunctions`.
3. You can now import this function in your React component and call on it.