# Work in Progress!

![bob](https://m.media-amazon.com/images/M/MV5BNjRlYjgwMWMtNDFmMy00OWQ0LWFhMTMtNWE3MTU4ZjQ3MjgyXkEyXkFqcGdeQXVyNzU1NzE3NTg@._V1_CR0,45,480,270_AL_UX477_CR0,0,477,268_AL_.jpg)

---
## Folder Structure
With Core-v4 open in your editor of choice, let's take a look at the folder structure.

The `src/` folder contains all of our React code that is viewable in the front end. In `Pages/`, we see each page of the website gets it's own folder. The folder has a `.js` file and optional `.css` file.

<p align="center">
<img src="https://cdn1.imggmi.com/uploads/2019/12/13/691e7d44c24fb1b55f515f922713e333-full.png" alt="pages folder">
</p>

## Adding to the Existing Structure
Let's add our own web page about our favorite food.

First, create a new branch using git.
```
git checkout -b tutorial
```

### Adding a Directory in Pages
I added a folder called `FavoriteFood/` and a file called `FavoriteFood.js`. The contents can be seen below:

<p align="center">
<img src="https://cdn1.imggmi.com/uploads/2019/12/13/f3df2b6c6f6878f5f112bbd32e9cd787-full.png" alt="pages folder">
</p>

### Adding our Component to Routes
Locate `src/App.js`. We first must import our component at the top of the file with:
```js
import FavoriteFood from './Pages/FavoriteFood/FavoriteFood'
```
Next, lets add a route among the `<Route />` components with:
```jsx
<Route exact path='/food' component={FavoriteFood} />
```

## Viewing our code in the browser
Run the front end of the application with:
```
npm run frontend
```
Shortly after, the webpage will load. By navigating to `localhost:3000/food` we can now see:

<p align="center">
<img src="https://cdn1.imggmi.com/uploads/2019/12/13/25cc643b2c3b818d92b8ddeaac5a1ee3-full.png" alt="pages folder">
</p>

Congratulations! You have added a new webpage to the site! You can save these changes to the branch below
```
git add .
git commit -m "added favorite food"
```