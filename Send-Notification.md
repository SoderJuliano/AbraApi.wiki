## Create a new simple Notification:

Everything you need provide is the title, the message as content and a key.
_Note that the key you provide will return all the notifications with the same key_


<br>
[Swagger](https://abra-api.top/api#/Notification/NotificationControllerController_createNotification)
<br>

<br>

```
POST /notifications HTTP/1.1
Host: api.abra.com
Content-Type: application/json

{ 
  "key": "!@ExempleKey",
  "title": "New message",
  "content": "You have received a new message."
}
```

## Custom Notification:

For further costumization you can use extra field in this JSON, see an exemple:

`{
  "title": "I`m a notification",
  "app": "My App",
  "appUrl": "myapp.com",
  "user": "myuser@example.com",
  "key": "!@ExempleKey",
  "language": "pt-br",
  "content": "This is a test notification"
}`

Above code into an image:

![image](https://github.com/SoderJuliano/AbraApi/assets/16232185/954ae780-47b6-4119-958f-603139ac9bad)


You can add appUrl, user, app and language. The user and appUrl will work as the same way that the 'key' field works, they will be used in combination with the key to retrieve your messages. 

[How retrieve Notifications?](https://github.com/SoderJuliano/AbraApi/wiki/Retrieve-Notifications)