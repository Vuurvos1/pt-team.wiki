# Hasing

_Sam de Kanter worked on this topic_

## Why use hashing

Hashing our passwords will protect them from attackt from inside because are passwords won't be stored as plain text. Also hasing makes it a lot harder to crack the passwords because normal strings get turned into strings of random characters. 

## What do we use to Hash

We use **bcrypt** to hash our passwords. Bcrypt is a hashing function designed by Niels Provos and David Mazières. It protects against Rainbow table attacks by salting its passwords. Bycrypt also is adaptive and can increase its itteration count to protect against brute force attacks. \
I will be using `node.bcrypt.js`, it is one of the more well maintained and whidely used encryption librarys. And it is very easy in use which.

## How to use Bycript

### Installing bcrypt

You can install bcrypt using NPM by entering `npm i bcrypt`in console

### Setting up bcrypt
First of all we require bcrypt and set the amount of salt rounds we want

```js
const bcrypt = require('bcrypt');
const saltRounds = 10;
```

### Hashing the password
🧂 Salting our passwords before we store them

```js
const psw = req.body.psw; // Password from the register form
const pswHash = bcrypt.hashSync(psw, saltRounds);
```

First we store the password from the registered form inside the `psw` variable. After that we hash the password using the bcrypt function and store it inside the `pswHash` variable.

### Compomparing passwords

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
To compare our hashed password with a non hashed password we can use the `bcrypt.compare` function which takes two arguments, a non hashed password and a hashed password and will then return a boolean if the passwords match. 
