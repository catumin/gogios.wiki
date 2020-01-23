# Notifiers

Notifiers are used to send out notifications each time a check changes state. So if a check goes from Success to Failed, Failed to Success, Timed Out to Failed, etc. a message will sent to each configured notifier containing some information about what happened. Here is an example Twilio notification:

![Text message from Twilio example](images/twilio_notif.jpg =300x450)

## Configuration

Notifiers are configured at the bottom of the gogios config. Each one will have a page in the sidebar, but the most require some sort of API or bot token and a target channel ID or phone number.
