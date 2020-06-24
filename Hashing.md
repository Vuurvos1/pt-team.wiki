# Hashing

_Sam de Kanter worked on this topic_

## Why use hashing

Hashing our passwords will protect them from attacks from inside because are passwords won't be stored as plain text. Also, hashing makes it a lot harder to crack the passwords because normal strings get turned into strings of random characters.

## A few of the hashing packages out there

- [Crypto-js](https://www.npmjs.com/package/crypto-js)
- [package-hash](https://www.npmjs.com/package/package-hash)
- [bcrypt](https://www.npmjs.com/package/bcrypt)

Although Crypto-js has way more downloads than bcrypt it also has a lot more issues, fewer contributors, and hasn't been updated as recently as bcrypt. Which makes me think that bcrypt is the safer option in this case.

## What do we use to Hash

We use **bcrypt** to hash our passwords. Bcrypt is a hashing function designed by Niels Provos and David Mazières. It protects against Rainbow table attacks by salting its passwords. Bycrypt also is adaptive and can increase its iteration count to protect against brute force attacks. and it looks easy in use since all the encrypting is handled by the package.

## How to use Bycript

### Installing bcrypt

You can install bcrypt using NPM by entering `npm i bcrypt` in console

### Setting up bcrypt

First of all, we require bcrypt and set the number of salt rounds we want. The higher the `saltRounds` number is the longer it will take for bcrypt to encrypt and decrypt your passwords, a higher saltRounds will make your password more secure by "shuffling" it more often but this security will come at the cost op speed. But 10 seems to be a nice middle ground between speed and security.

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

First, we store the password from the registered form inside the `psw` variable. After that, we hash the password using the bcrypt function and store it inside the `pswHash` variable.

doing this can turn a simple string like `"123"` into a complex string like `$2b$10$WpWkYumGEi.qflw/l0CPCO0DXzwE/h4xP.Y56QGmhCytElmfFk5Du`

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

To compare our hashed password with a non hashed password we can use the `bcrypt.compare` function which takes two arguments, a non hashed password and a hashed password, and will then return a boolean if the passwords match.

## Sources

A good npm module for hashing and salting user login/passwd? (2015, December 10). Stack Overflow. https://stackoverflow.com/questions/34200604/a-good-npm-module-for-hashing-and-salting-user-login-passwd

Wikipedia contributors. (2020, June 13). Bcrypt. Retrieved 14 June 2020, from https://en.wikipedia.org/wiki/Bcrypt
