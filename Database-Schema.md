![slackluster](https://user-images.githubusercontent.com/8154112/172444746-696c354f-71cc-464e-b83c-f1bc82b78df3.png)

https://dbdiagram.io/d/629f765854ce263527798b2f

Note all tables have: createdAt updatedAt
```
table Users {
  id serial [pk]
  email varcharacter [not null, unique] //100
  hashedPassword varcharacter [not null] //255
  username varcharacter [not null, unique] //50,no space
  title varcharacter [null] //100
  onlineStatus boolean [not null]
  imageUrl varcharacter [not null]
}


table Channels {
  id serial [pk]
  ownerId integer [not null]
  name varcharacter [not null, unique] //100
  topic varcharacter [null] //100
  description varcharacter [null] //255
  private boolean [not null] //default false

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
  content text [null]
}

Ref: "Messages"."ownerId" > "Users"."id"
Ref: "Messages"."channelId" > "Channels"."id"
Ref: "Messages"."groupId" > "Groups"."id"
Ref: "Messages"."threadId" > "Messages"."id"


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


```