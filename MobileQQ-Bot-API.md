## Making requests

All queries to the MobileQQ Bot API must be served over HTTPS and need to be presented in this form: 
`https://example.com/bot<TOKEN>/<METHOD_NAME>`. Like this for example:

```
https://example.com/bot10000:ABC-DEF1234ghIkl-zyx57W2v1u123ew11/sendMessage
```

## Available types

### Message

This object represents a message.

| Field       | Type    | Description                                |
|-------------|---------|--------------------------------------------|
| message_id  | Integer | Unique message identifier inside this chat |
| sender_chat | String  |                                            |
| date        | Integer | Date the message was sent in Unix time     |

## Available methods

### sendMessage

Use this method to send text messages. On success, the sent [Message](#Message) is returned.

| Parameter  | Type   | Required |
|------------|--------|----------|
| chat_id    | String | Yes      |
| text       | String | Yes      |
| parse_mode | String | Optional |
