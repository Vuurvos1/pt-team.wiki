# Routing

_Sam de Kanter worked on this topic_

## Moving routes to different files for a cleaner index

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

Inside each route file

```js
const express = require('express');
const router = express.Router();

router.get('/login', (req, res) => {
  res.render('./login.ejs');
});

router.post('/login', (req, res) => {
  res.redirect('/like');
});

module.exports = router;
```

## Inside the index.js

```js
app.use(require('./routes/routes'));
```
