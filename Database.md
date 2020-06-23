# Database

## Which database are we using?

We are using MongoDB, which is a NoSQL database with a JSON like data structure. One of the main reasons we chose MongoDB is that you can make one free database. It also is very versatile and there are a lot of ways to request specific data from inside the database. One of the downsides of MongoDB is the relation between databases though. It can be hard to find related data inside two different collections.

## Collections

### users

| Tables    |   Type   |              Value |
| --------- | :------: | -----------------: |
| \_id      | ObjectId |         MongoDB id |
| name      |  string  |             Moffel |
| mid       |  string  |                 de |
| surname   |  string  |                Mol |
| gender    |  string  |               male |
| age       |   int    |                 28 |
| email     |  string  |      moffle@mol.nl |
| password  |  string  |      hashed string |
| likes     |  array   | [userId1, userId2] |
| megalikes |  array   | [userId1, userId2] |
| likeIndex |   int    |                  6 |

### chats

| Tables       |   Type   |                  Value |
| ------------ | :------: | ---------------------: |
| \_id         | ObjectId |             MongoDB id |
| participants |  array   | ['userId1', 'userId2'] |
| messages     |  array   | [{message}, {message}] |

#### Message object

| Object           |  Type  |                         Value |
| ---------------- | :----: | ----------------------------: |
| messages.sender  | string |                     sender id |
| messages.content | string |                       message |
| messages.time    |  date  | 2020-06-01T17:05:05.207+00:00 |
| messages.media   | string |                   gif or text |

### Questions

| Tables       |   Type   |                  Value |
| ------------ | :------: | ---------------------: |
| \_id         | ObjectId |             MongoDB id |
| questionO    |  boolean |          true or false |
| questionT    |  intiger |                 number |
| questionTh   |  string  |                   text |
| questionF    |  boolean |          true or false |


## Database access

Each developer created there own accaunt to acces the information inside the database with there own login information.

## Nework access

During development we only added our own ips to acces the database, later when deploying we whitelisted the `0.0.0.0` IP so anyone could connect to the database

## Sources
MongoDB. (n.d.). Why Use MongoDB & When to Use It? Retrieved June 20, 2020, from https://www.mongodb.com/why-use-mongodb