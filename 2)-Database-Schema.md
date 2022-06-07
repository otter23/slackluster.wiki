pass

```
table Users {
  id serial [pk]
  username varcharacter [not null, unique] //50,no space
  email varcharacter [not null, unique] //100
  hashedPassword varcharacter [not null]
  onlineStatus boolean [not null]
  profileImageUrl varcharacter [not null]
}

table Channels {
  id serial [pk]
  ownerId integer [not null]
  name varcharacter [not null, unique] //150
  description varcharacter [not null]
  private boolean [not null]

}
Ref: "Channels"."ownerId" > "Users"."id"

table JoinUsersChannels {
  id serial [pk]
  userId integer [not null]
  channelId integer [not null]
}

Ref: "Users"."id" < "JoinUsersChannels"."userId"
Ref: "Channels"."id" < "JoinUsersChannels"."channelId"

table Messages {
  id serial [pk]
  userId integer [not null]
  channelId integer [not null]
  groupId integer [null]
  threadId [null]
  content text
}

table Groups {
  id serial [pk]
  name varcharacter [not null, unique]
}

table JoinArtistsTags {
  id serial [pk]
  artistId integer [not null]
  tagId integer [not null]
}

Ref: "Artists"."id" < "JoinArtistsTags"."artistId"
Ref: "Tags"."id" < "JoinArtistsTags"."tagId"


```