# Database structuur

Dit is de collectie voor de gebruikers van de applicatie.

```Javascript
Collection: users
{
    _id: ObjectId("609fec310cd4f4017c357971")                               ObjectId
    name: "Milan"                                                           String
    displayname: "milannnn"                                                 String
    email: "milan@hotmail.com"                                              String
    avatar: "avatar-1621093425526.jpg"                                      String
    banner: "banner-1621093425523.jpg"                                      String
    description: "Sed ut perspiciatis unde omnis iste..."                   String
    playstyle: "casual"                                                     String
    playtime: "onetime"                                                     String
    dislikedBy: ["johnny47"]                                                Array, String
    likedBy: ["akshay"]                                                     Array, String
}
```

Dit is de collectie voor de games van de applicatie.

```Javascript
Collection: games
{
    _id: ObjectId("609fec310cd4f4017c357971")                               ObjectId
    genres: ["Action", "Battle Royale"]                                     Array, String
    likedBy: ["akshay"]                                                     Array, String
    title: "Fortnite"                                                       String
    titleSlug: "fortnite"                                                   String
    image: "fortnite.jpg"                                                   String
}
```

Dit is de collectie voor de conversations van de applicatie.

```Javascript
Collection: conversations
{
    _id: ObjectId("609fec310cd4f4017c357971")                               ObjectId
    users: ["akshay", "daan"]                                               Array, String
    mesages: [Object[_id, userSender, message]                              Array, Object, ObjectId, String, String
}
```

Dit is de collectie voor de sessions van de applicatie.

```Javascript
Collection: sessions
{
    _id: "609fec310cd4f4017c357971"                                         String
    expires: 2021-06-18T16:59:12.837+00:00                                  Date
    session: {"cookie": {"originalMaxAge":null,"expires":null,
                         "httpOnly":true,"path":"/"}, 
                         "passport":{"user":"60ba3b6b75e55b0c0fc9deb2"}}    String
}
```