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
| ----------- | ------- | ------------------------------------------ |
| message_id  | Integer | Unique message identifier inside this chat |
| sender_chat | String  |                                            |
| date        | Integer | Date the message was sent in Unix time     |

## Available methods

### sendMessage

Use this method to send text messages. On success, the sent [Message](#Message) is returned.

| Parameter  | Type   | Required |
| ---------- | ------ | -------- |
| chat_id    | String | Yes      |
| text       | String | Yes      |
| parse_mode | String | Optional |

> `chat_id` is the unique identifier for the target chat (in the format @<PEER*ID>*<USER_ID>,
> e.g., @0_10000 for chat with user 10000, @10000_0 for chat with peer 10000, @10000_10001 for chat with user 10001 in peer 10000, etc.)
>
> `parse_mode` is the mode for parsing entities in the message text. Default `mark`.
>
> NOTE: the peer can be a group or a discuss.

### sendPhoto

Use this method to send photos. On success, the sent [Message](#Message) is returned.

| Parameter | Type   | Required |
| --------- | ------ | -------- |
| chat_id   | String | Yes      |
| photo     | String | Yes      |

> `chat_id` is the unique identifier for the target chat (in the format @<PEER*ID>*<USER_ID>,
> e.g., @0_10000 for chat with user 10000, @10000_0 for chat with peer 10000, @10000_10001 for chat with user 10001 in peer 10000, etc.)
>
> NOTE: the peer can be a group or a discuss.
