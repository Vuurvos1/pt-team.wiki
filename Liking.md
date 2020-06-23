# Liking

## Jobstory
>When I am bored during the Corona period, on my phone and in the need of social contact with like minded people, I want to be able to quickly find these like minded people and decide whether I think they would like me too, so I can make a collection of people that I like and be able to add more, or remove people from the collection.

![Liken gif](images/gif_liken.gif)

You did it, You logged in to your account! Now the fun begins. You are able to see other people that signed up just as you just did. You can decide if you like the person on your screen or you don't. There are three options for liking other people: like, dislike and MEGALIKE. The users you dislike will be skipped over and will not be added to anything in the database. When you like someone on the ohter hand, the user you liked will be added to the sesssion id in the database, so these liked users will only be added to the data-object of the currently logged in account.

![object id](images/objectId_liken.PNG)  

It works the same for megaliking, only than the liked users get added to the megalikes array instead of the likes array in the database.  

When the other user likes you back, his account will be displayed on the chat page. More about this feature [here](https://github.com/Vuurvos1/projectTechGroup/wiki/Chatting).  

![load in chat](images/load_users.PNG)  

To see the more in depth research about this liking feature consider taking a visit at this [repository wiki](https://github.com/SimonPlanje/DatingApp/wiki).  
 
### Sources
display age from birthdate: \
Hammad, S. (2011, April 2). JQuery Age calculation on date. Stack Overflow. https://stackoverflow.com/questions/5524743/jquery-age-calculation-on-date