![slackluster](https://user-images.githubusercontent.com/8154112/172482321-db96a007-ec42-443c-99d5-77db1cea59ca.png)

```
npx sequelize model:generate --name User --attributes email:string,hashedPassword:string,username:string,title:string,onlineStatus:boolean,imageUrl:text
npx sequelize model:generate --name Channels --attributes ownerId:integer,name:string,topic:string,description:string,isPrivate:boolean
npx sequelize model:generate --name Groups --attributes creatorId:integer
npx sequelize model:generate --name Threads --attributes creatorId:integer
npx sequelize model:generate --name Messages --attributes ownerId:integer,channelId:integer,groupId:integer,threadId:integer,content:text
npx sequelize model:generate --name UserChannels --attributes userId:integer,channelId:integer
npx sequelize model:generate --name UserGroups --attributes userId:integer,groupId:integer,hidden:boolean

npx dotenv sequelize db:migrate

npx sequelize seed:generate --name demo-user-data &&
npx sequelize seed:generate --name channel-data &&
npx sequelize seed:generate --name group-data &&
npx sequelize seed:generate --name message-data &&
npx sequelize seed:generate --name thread-data &&
npx sequelize seed:generate --name usersChannels-data
npx sequelize seed:generate --name usersGroups-data

npx dotenv sequelize db:seed:all
```


Note all tables have: createdAt updatedAt
```
table Users {
  id serial [pk]
  email varcharacter [not null, unique] //100
  hashedPassword varcharacter [not null] //255
  username varcharacter [not null, unique] //30
  title varcharacter [null] //100
  onlineStatus boolean [not null]
  imageUrl text [null]
}


table Channels {
  id serial [pk]
  ownerId integer [not null]
  name varcharacter [not null, unique] //80 no: spaces, periods, or most punctuation. just - or _
  topic varcharacter [null] //250
  description varcharacter [null] //250
  isPrivate boolean [not null] //default false

}
Ref: "Channels"."ownerId" > "Users"."id"


table UsersChannels {
  id serial [pk]
  userId integer [not null]
  channelId integer [not null]
}

Ref: "Users"."id" < "UsersChannels"."userId"
Ref: "Channels"."id" < "UsersChannels"."channelId"


table Messages {
  id serial [pk]
  ownerId integer [not null]
  channelId integer [null]
  groupId integer [null]
  threadId integer [null]
  content text [not null]
}

Ref: "Messages"."ownerId" > "Users"."id"
Ref: "Messages"."channelId" > "Channels"."id"
Ref: "Messages"."groupId" > "Groups"."id"
Ref: "Messages"."threadId" > "Threads"."id"


table Groups {
  id serial [pk]
  creatorId varcharacter [not null, unique]
}

Ref: "Groups"."creatorId" > "Users"."id"

table UsersGroups {
  id serial [pk]
  userId integer [not null]
  groupId integer [not null]
  hidden boolean [not null] //default false
}

Ref: "Users"."id" < "UsersGroups"."userId"
Ref: "Groups"."id" < "UsersGroups"."groupId"

table Threads {
  id serial [pk]
  creatorId varcharacter [not null, unique]
}

Ref: "Threads"."creatorId" > "Users"."id"
```