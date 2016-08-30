# Troubleshooting

#### <a name="1"></a> Why am I getting `Failed to add watcher for dir ... Too many open files` or `Could not create websocket server: Out of resources` error?

It happens when GWatchD reaches max open files limit given by Your system. You can increase this limit on Your own risk.

##### Solution for MacOS

Limits are controlled by [launchd](https://en.wikipedia.org/wiki/Launchd) and they are modifiable by `launchctl` command. If You want to increase the limit to 100000 opened filed, just run as root:

`launchctl limit maxfiles 100000 100000`

That should be enough, but if not, execute below command as user which runs GWatchD:

`ulimit -n 100000`

This will change limits only for current session, so if You want to do it permanently, use [launchd](https://en.wikipedia.org/wiki/Launchd):

1. Create new file in `/Library/LaunchDaemons/` called for example `environment.plist`
2. Put the content to created file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>my.startup</string>
  <key>ProgramArguments</key>
  <array>
    <string>sh</string>
    <string>-c</string>
    <string>
    launchctl limit maxfiles 100000 100000
    </string>

  </array>
  <key>RunAtLoad</key>
  <true/>
</dict>
</plist>
```
This service will be executed by launchd as root on startup.

3. If You want to load limit immadietly, execute as root `launchctl load /Library/LaunchDaemons/environment.plist`