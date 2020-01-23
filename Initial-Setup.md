# Initial Setup

gogios out of the box should be completely ready to go, aside from needing checks written and notifiers enabled.

## Writing Checks

gogios reads from `/etc/gogios/checks.json` and executes commands from top to bottom. A check follows the format of:

```
{
    "id": "1",
    "title": "Integrity of Service Engine",
    "command": "echo working",
    "expected": "working"
}
```

Where:

ID: The ID of the check. Currently only for use with the REST API. Should be a number.

Title: The name of the check that will be displayed in the web interface.

Command: A command that will be executed in a non-privileged `sh` shell.

Expected: The output that should be given by that command.


An example of a more realistic check would be something like:

```
{
    "id": "3",
    "title": "Web",
    "command": "curl -I https://angrysysadmins.tech",
    "expected": "200 OK"
}
```

This would be checking that a website is available and responding with the correct status code. If your command does not exit in time, the status will be set to Timed Out.

## The Config File

The default gogios config file is `/etc/gogios/gogios.toml`. Each option has a brief explanation comment above it. The main things of note are:

interval = How often should checks be run. The default is three minutes, but it can be increased or decreased depending on your needs. Try to avoid having the interval be lower than the time it takes for checks to run.

timeout = If a check takes longer than this value it will be terminated and the status set to "Time Out".

IP and api_ip = By default the web interface and REST API can only be accessed on localhost. I recommend setting up an nginx reverse proxy instead of changing this value, but if you want it available to any system that can hit this server's IP, change this to "0.0.0.0".

Notifiers will each have their own wiki page that you can find in the sidebar.