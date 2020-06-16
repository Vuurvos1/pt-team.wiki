# Database

## Which database are we using?

We are using MongoDB, which is a NoSQL database with a json like datastructure

## Collections

### users

| Tables    |   Type   |              Value |
| --------- | :------: | -----------------: |
| \_id      | ObjectId |     auto increment |
| name      |  string  |             Moffel |
| mid       |  string  |                 de |
| surname   |  string  |                Mol |
| gender    |  string  |               male |
| age       |   int    |                 28 |
| email     |  string  |      moffle@mol.nl |
| password  |  string  |      hashed string |
| likes     |  array   | [userId1, userId2] |
| likeIndex |   int    |                  6 |

### chats

| Tables       |   Type   |                  Value |
| ------------ | :------: | ---------------------: |
| \_id         | ObjectId |         auto increment |
| participants |  array   | ['userId1', 'userId2'] |
| messages     |  array   | [{message}, {message}] |

#### Message object

| Object           |  Type  |                         Value |
| ---------------- | :----: | ----------------------------: |
| messages.sender  | string |                     sender id |
| messages.content | string |                       message |
| messages.time    |  date  | 2020-06-01T17:05:05.207+00:00 |

## Database acces

Each developer added there own accaunt to the database so they could login using there own login information

## Nework acces

During development we only added our own ips to acces the database, later when deploying we whitelisted the `0.0.0.0` IP so anyone could connect to the database
