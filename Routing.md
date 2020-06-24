# Routing

_Sam de Kanter worked on this topic_

To future proof our project we started with setting up routes into different files. Splitting up our app into multiple routes into different files is nice when you are working in a team, and want to keep your code maintainable on a larger scale. Because everyone is working in multiple files instead of a single one this can prevent a lot of merge conflicts. Splitting up the routing will also help with the maintainability by putting things that belong together in separate files which makes searching for features and editing them a lot easier.

## Creating route files for a cleaner index

To keep our files nice and neat we first create a main router file that requires all other routes, doing it this way makes it that you only have to require one file in your `server.js` instead of having to require each route seperatly inside the `server.js` file

**Main routes file**

```js
const express = require('express');
const router = express.Router();

// Routes
const index = require('./index');
const login = require('./login');
const error = require('./error');

router.use('/', index);
router.use('/', login);
router.use('/', error);

module.exports = router;
```

Inside each route files, we require the express and the router

```js
const express = require('express');
const router = express.Router();

router.get('/login', (req, res) => {
  res.render('./login.ejs');
});

router.post('/login', (req, res) => {
  res.redirect('/like');
});.

module.exports = router;
```

After all this setup we can now require our routes.js inside our main server.js, note that we placed the routes.js inside a routes folder containing all the route files

```js
app.use(require('./routes/routes'));
```

## Sources

Expressjs. (n.d.). Express routing. Retrieved June 23, 2020, from https://expressjs.com/en/guide/routing.html

Geeks for Geeks. (2019, July 26). Routing in Node.js. GeeksforGeeks. https://www.geeksforgeeks.org/routing-in-node-js/
