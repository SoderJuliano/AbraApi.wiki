## This endpoint allows you to retrieve all registered notifications by key.

Here you are going to use the 'key' you've provided during the creation.

`GET /notifications/retrieve?key=!@ExempleKey`

As response you will have an array of notifications:
 Exemple:

`
[
  {
    "id": "a462ea672aa0akf4069ac1al",
    "title": "New message",
    "content": "You have received a new message.",
    "dateCreated": "2023-06-11T14:09:49.081Z",
    "read": false
  },
  {
    "id": "a882ea679aa0akf4069ac1aa",
    "title": "Profile update",
    "content": "Your profile has been successfully updated.",
    "dateCreated": "2023-06-11T14:09:49.081Z",
    "dateUpdated": "2023-06-11T14:09:49.081Z",
    "read": true
  }
]
`

Image of above code:

![image](https://github.com/SoderJuliano/AbraApi/assets/16232185/173070d3-6b3b-4302-b053-41bab11dd710)

If you'd provide more infos with a custom Notification, you'll need them also to return that one, see below:

`https://abra-api.top/notifications/retrieve?user=myuser%40gmail.com&url=myapp.url.com&key=%21%40KeyExemple`

Here we will find Notifications for the user, and for the app url site and with the provided key.