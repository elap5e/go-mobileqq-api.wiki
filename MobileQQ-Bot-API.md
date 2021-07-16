## Making requests

All queries to the MobileQQ Bot API must be served over HTTPS and need to be presented in this form:
`https://example.com/bot<TOKEN>/<METHOD_NAME>`. Like this for example:

```
https://example.com/bot10000:ABC-DEF1234ghIkl-zyx57W2v1u123ew11/sendMessage
```

## Available types

### Message

This object represents a message.

| Field       | Type                             | Description                                                                |
| ----------- | -------------------------------- | -------------------------------------------------------------------------- |
| message_id  | Integer                          | Unique message identifier inside this chat                                 |
| sender_chat | String                           |                                                                            |
| date        | Integer                          | Date the message was sent in Unix time                                     |
| text        | String                           | For text messages, the actual UTF-8 text of the message, 0-4096 characters |
| photo       | Array of [PhotoSize](#PhotoSize) | Optional. Message is a photo, available sizes of the photo                 |

### MessageId

This object represents a unique message identifier.

| Field      | Type    | Description               |
| ---------- | ------- | ------------------------- |
| message_id | Integer | Unique message identifier |

### PhotoSize

This object represents one size of a photo or a file / sticker thumbnail.

| Field          | Type    | Description                                                                                                                                      |
| -------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| file_id        | String  | Identifier for this file, which can be used to download or reuse the file                                                                        |
| file_unique_id | String  | Unique identifier for this file, which is supposed to be the same over time and for different bots. Can't be used to download or reuse the file. |
| width          | Integer | Photo width                                                                                                                                      |
| height         | Integer | Photo height                                                                                                                                     |
| file_size      | Integer | Optional. File size                                                                                                                              |

### InputFile

This object represents the contents of a file to be uploaded.
Must be posted using multipart/form-data in the usual way that files are uploaded via the browser.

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

| Parameter  | Type                              | Required |
| ---------- | --------------------------------- | -------- |
| chat_id    | String                            | Yes      |
| photo      | [InputFile](#InputFile) or String | Yes      |
| caption    | String                            | Optional |
| parse_mode | String                            | Optional |

> `photo` is the photo to send. Pass a file_path as String to send a photo that exists on the hard-drive,
> pass an HTTP URL as a String to get a photo from the Internet,
> or upload a new photo using multipart/form-data.
