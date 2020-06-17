# Hasing

_Sam de Kanter worked on this topic_

## Why use hashing

It is overall bad practise to do, and if your database where to get hacked/compromised the users passwords would be safe since they where encrypted.

## What do we use to Hash

We use **bcrypt**, it is one of the more well maintained and whidely used encryption librarys. And it is easy in use which is also very nice.

## How to use Bycript

First of all we require bcrypt and set the amount of salt rounds we want

```js
const bcrypt = require('bcrypt');
const saltRounds = 10;
```

🧂 Salting our passwords before we store them

```js
const psw = req.body.psw; // Password from the register form
const pswHash = bcrypt.hashSync(psw, saltRounds);
```

Compomparing passwords

```js
const password = req.body.psw; // Login form password
const match = await bcrypt.compare(password, user.password);

// Check if the passwords matched
if (match) {
  // If there was a match go to the dashboard
  res.redirect('/dashboard');
} else {
  // If no match go back to the login page
  res.redirect('/login');
}
```
