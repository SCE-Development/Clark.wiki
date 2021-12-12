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

## Creating a New Directory for Your Server
In the `api` directory of Core-v4, create a new directory called `animal_api`. This will hold all the code for your server.

## Creating Your Own Model
SCE's backend makes use of the Mongoose library for interacting with MongoDB. Below is an example of creating said schema. For further details on schemas, check out the [Mongoose docs](https://mongoosejs.com/docs/guide.html).

Let's say we want to create a collection of different Animals. Each Animal in the collection will store information such as the Name, Description and a lifespan in years. Turning this into a schema, we get:

`api/animal_api/models/Animal.js`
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

## Defining HTTP Request Handlers
We now need to define handlers for our MongoDB Collection to create, read, update and delete data. Create a new file called `Animal.js` from a new directory called `routes`, within your `animal_api` directory.

### Imports
At the top of your file, we need to import some predefined variables and libraries.
`api/animal_api/routes/Animal.js`
```js
const express = require('express');
const router = express.Router();
const Animal = require('../models/Animal');
```

The above snippet imports express and the Animal schema we defined above so we can interact with the Animal collection in MongoDB.


### Creating Data
```js
router.post('/createAnimal', (req, res) => {
  const { lifespan } = req.body;
  const numberSent = !Number.isNaN(Number(lifespan));

  const newEvent = new Animal({
    title: req.body.title,
    description: req.body.description,
    lifespan: numberSent ? Number(lifespan) : undefined,
  });

  Animal.create(newEvent, (error, post) => {
    if (error) {
      return res.sendStatus(BAD_REQUEST);
    }
    return res.json(post);
  });
});
```


### Reading Data
```js
router.get('/getAnimals', (req, res) => {
  Animal.find()
    .then(items => res.status(OK).send(items))
    .catch(error => {
      res.status(BAD_REQUEST).send({ error, message: 'Getting animals failed' });
    });
});
```

### Updating Data
```js
router.post('/editAnimal', (req, res) => {
  const {
    title,
    description,
    lifespan,
  } = req.body;

  Animal.findOne({ _id: req.body.id })
    .then(Animal => {
      Animal.title = title || Animal.title;
      Animal.description = description || Animal.description;
      Animal.lifespan = lifespan || Animal.lifespan;
      Animal
        .save()
        .then(ret => {
          res.sendStatus(OK);
        })
        .catch(error => {
          res.sendS(BAD_REQUEST);
        });
    })
    .catch(error => {
      res.sendStatus(NOT_FOUND);
    });
});
```


### Deleting Data
Below is a function that takes an HTTP delete request. It expects one parameter in the JSON body which is the MongoDB ID of the document that is to be deleted.


```js
router.delete('/deleteAnimal', (req, res) => {
  Animal.deleteOne({ _id: req.body.id })
    .then(event => {
      console.log(event);
      res.status(OK).json({ event: 'event successfully deleted' });
    })
    .catch(error => {
      res.status(BAD_REQUEST).send({ error, message: 'deleting event failed' });
    });
});
```

## Defining a Server Class
`api/animal_api/server.js`

- talk about class and how it expects an array of endpoints


```js
const { SceHttpServer } = require('../util/SceHttpServer');

function main() {
  const API_ENDPOINTS = [
    __dirname + '/routes/Animal.js',
  ];
  const animalServer = new SceHttpServer(API_ENDPOINTS, 8084, '/animalapi/');
  animalServer.initializeEndpoints().then(() => {
    animalServer.openConnection();
  });
}

main();

```


## Testing With Postman
Your `animal_api` directory should now have a layout like:
```
├── models
│   └── Animal.js
├── routes
│   └── Animal.js
└── server.js
```

### Creating a Document
![image](https://user-images.githubusercontent.com/36345325/145731651-8cb7735a-7469-4cf3-9f6d-355665c79c1d.png)

### Reading all Documents
![image](https://user-images.githubusercontent.com/36345325/145731908-c9bedf89-625d-4619-b58f-d9082956d258.png)


### Updating a Document
![image](https://user-images.githubusercontent.com/36345325/145732133-8ea4ec5c-73a5-44a1-b8e9-e732382d4e6a.png)


### Deleting a Document
![image](https://user-images.githubusercontent.com/36345325/145732195-f3b9afc8-daa2-4b12-b44b-73aedcd9e8c9.png)

