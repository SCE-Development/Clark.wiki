Looking at our architecture diagram on the `Our Code Structure` wiki page ([link](https://github.com/SCE-Development/Core-v4/wiki/Our-Code-Structure#architecture-diagram)), we have four different servers running in SCE's backend. "This is complicated 😭! How does it work 🤔?" you ask. The best way to learn is if you create a fifth one on your own.

## General Layout of an SCE Server
One of the four servers (as of 12/11/21) is the logging_api (see [`api/logging_api`](https://github.com/SCE-Development/Core-v4/blob/0b7ddfa898c6d3c242ce42154ee7dab2ded6a219/api/logging_api)). Clicking on the link, you should see the below layout

![image](https://user-images.githubusercontent.com/36345325/145697098-ee1771d6-6b9b-4832-b40b-bd183aceabb8.png)

### Explanation of each compoment
Ignoring the `Dockerfile`, we see `models`, `routes` and `server.js`. In a nutshell:

- `models` is for defining MongoDB Schemas (if any)
- `routes` is for defining Express HTTP request handlers
- `server.js` runs the server itself.

Let's create our own of the three to understand them in depth!

## Creating Your Own Model

## Defining a Server Class


