Looking at our architecture diagram on the `Our Code Structure` wiki page ([link](https://github.com/SCE-Development/Core-v4/wiki/Our-Code-Structure#architecture-diagram)), we have different servers running in SCE's backend. "This is complicated 😭! How does it work 🤔?" you ask. The best way to learn is if you create another one on your own.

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
SCE's backend makes use of the Mongoose library for interacting with MongoDB. Below is an example of creating said schema. For further details on schemas, check out the [Mongoose docs](https://mongoosejs.com/docs/guide.html).

Let's say we want to create a collection of different Animals. Each Animal in the collection will store information such as the Name, Description and a lifespan in years. Turning this into a schema, we get:

```js
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const AnimalsSchema = new Schema(
  {
    name: {
      type: String,
      required: true
    },
    description: {
      type: String,
      default: 'No description provided.'
    },
    lifespan: {
        type: Number,
    }
  },
  { collection: 'Animals' }
);

module.exports = mongoose.model('Animals', AnimalsSchema);
```

## Defining a Server Class


