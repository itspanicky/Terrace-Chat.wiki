Terrace Chat is a Group Chat with 3 boys and 3 girls focused on making lifelong friends out of strangers. 

1. New account creation, login (07/??/2019, 2 days)
Facilitated With: 
Database: (NoSQL) MongoD
Routing: NodeJS and Express
Websocket: Socket.io

# Users
+ Users can sign up, log in, log out
+ Users must log in to use app (upload photos, edit profile)
+ Users can only be in one GroupChat at a time.

# LivingRooms
+ LivingRoom consists of 6 people. 
+ Everytime a user is created, backend looks to see if there are at least three guys and three girls who currently 
aren't in a LivingRoom. If this is true a new LivingRoom is created and all those Users will update to belong to a LivingRoom.

# Messages
+ Messages belong to a user and belong to a LivingRoom.
+ Messages are sent through websockets. (Need more info)


2. Hosting on Heroku (07/??/2019)