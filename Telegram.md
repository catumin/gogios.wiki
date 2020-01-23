The Telegram notifier makes use of a Telegram bot and can send messages to an array of groups or users. To get an API, message the [@botfather](https://t.me/botfather) and follow the instructions. At the end of that short process you will have the string to copy into the api field.

Next you need at least one chat/channel ID. The easiest way to get these is to use the Telegram web client. The URL will be formatted something like this: `https://web.telegram.org/#/im?p=g000000000` where the 0's are your chat ID. Replace the 'g' with a '-' and that is what you will put in your config. Super groups ID's go from the 's' to the '_', don't include anything after the '_' (still replace the 's' with '-' when filling out the config).

response_timeout is how long to wait for a return code from Telegram.

At the end you should have something like this:

```
[[notifiers.telegram]]
  ## Telegram bot API key
  api = "000000000:00000000-00000000000000000000000000"
  ## Chat to post to, usually a negative number for groups and a positive one for direct
  chats = ["-0000000000000"]

  ## HTTP response timeout (default: 10s)
  response_timeout = "10s"
```