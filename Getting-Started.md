## Try MobileQQ API in Go

Waiting for `v0.1.0-pre`, or you can build it from source.

```bash
# build from source
go get -u github.com/elap5e/go-mobileqq-api/cmd/go-mobileqq-api
go get -u github.com/elap5e/go-mobileqq-api/cmd/go-mobileqq-echo

# generate config.yaml template
go-mobileqq-api

# add your account into config.yaml
vi ~/.goqq-dev/config.yaml

# enjoy it!
go-mobileqq-echo
```

> **NOTE:** Unstable version, you may lose everything if you ***DO NOT KNOW*** what you did!

### Auth

1. Captcha **[recommand]** (click twice! open the link and drag the slider)
2. Picture verification
3. SMS Code verification 
4. Auto-processing auth response
5. Auth without password (signature auth)

### Message

1. Receiving and sending `plain text` messages
2. Receiving private and group messages
3. Sending private messages
4. Markdown message decoding

### _Not support now_

1. Auto-reconnect
2. Sending message other than `plain text`
3. Protocol other than `android-tablet`

## TODO

> just a plan here

### Release `v0.1.0-pre`

1. `Markdown` messages
2. Sending messages
4. Multi-users login

### Future plan

1. Using local database (Release `v0.1.0`)
2. Protocols implement (Release `v0.1.0`)
3. `Telegram Bot API`
