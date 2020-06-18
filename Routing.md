# Routing

_Sam de Kanter worked on this topic_

Putting all server code in one server.js file can become quite the mess fast, and even more so when you are working on a project with multiple people. Spliting up the server.js file in multiple routes will make the code more maintainable and readable by putting code that belongs together in its own route.

## Creating route files for a cleaner index
To keep our files nice and neat we first create a main router file that requires all other routes, doing it this way makes it that you only have to require one file in your server.js 

**Main routes file**
```js
const express = require('express');
const router = express.Router();

// Routes
const index = require('./index');
const login = require('./login');
const register = require('./register');
const liken = require('./likepage');
const chat = require('./chat');
const error = require('./error');

router.use('/', index);
router.use('/', login);
router.use('/', register);
router.use('/', liken);
router.use('/', chat);
router.use('/', error);

module.exports = router;
```

Inside each route files we require the express and the router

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

After all this setup we can now require our routes.js inside our main server.jsj, note that we placed the routes.js inside a routes folder contianing all the route files

```js
app.use(require('./routes/routes'));
```
