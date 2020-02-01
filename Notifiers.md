# Notifiers

Notifiers are used to send out notifications when a check changes state. For example when a check's status changes from 'Success' to 'Failed' or 'Timed Out' to 'Success', a message will sent to each configured notifier containing information about what happened. The following is an example using the Twilio notifier:

<img src="./images/twilio_notif.jpg" width="300" height="450" />

## Configuration

You can configure notifiers in the last section of the gogios config. Each notifier will have a page in the sidebar. Generally, each will require some sort of API or bot token and a target channel ID or phone number.
