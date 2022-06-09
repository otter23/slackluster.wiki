![slackluster](https://github.com/otter23/slackluster/blob/main/backend/db/db-diagram.png)

https://dbdiagram.io/d/629f765854ce263527798b2f


Note all tables have: createdAt updatedAt
```
table Users {
  id serial [pk]
  email varcharacter [not null, unique] //100
  hashedPassword varcharacter [not null] //255
  username varcharacter [not null, unique] //30
  title varcharacter [null] //100
  state varcharacter [null] //100
  status varcharacter [null] //100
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
  creatorId integer [not null]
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
  creatorId integer [not null]
}
Ref: "Threads"."creatorId" > "Users"."id"
```