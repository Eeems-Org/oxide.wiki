API
===
You can find the DBus API Specification [here](https://gist.github.com/Eeems/728d4ec836b156d880ce521ab50e5d40#file-01-overview-md). While this was the initial specification that was used for development, the actual implementation may not have been completely faithful to it due to technical issues that had to be resolved. You can find the technical DBus specification [https://github.com/Eeems/oxide/tree/master/interfaces](here), and examples of it's consumption in some of the embedded applications (e.g. [fret](https://github.com/Eeems/oxide/tree/master/applications/screenshot-tool))

Oxide Application Registration Specification
============================================
Oxide application registration files are used to indicate to the Oxide system service (tarnish) that an application is installed on the system. It's meant to facilitate package managers adding applications and having them show up in the launcher while tarnish is not running. These files must have a file extension of `oxide` and must be located in `/opt/usr/share/applications`. The file format is currently json. Below is an example file:
```json
{
  "displayName": "Sample application",
  "description": "This is a sample application",
  "bin": "/opt/bin/sample-application",
  "flags": ["chroot"],
  "type": "foreground",
  "permissions": ["power"],
  "directories": ["/home/root"],
  "workingDirectory": "/home/root",
  "environment": {
    "QDBUS_DEBUG": "1"
  },
  "events": {
    "resume": "touch /tmp/.sample-running",
    "pause": "rm /tmp/.sample-running",
    "stop": "rm /tmp/.sample-running"
  }
}
```

Properties
----------
| Property | Type | Required | Description |
| ------------- | ------------- | ------------- | ------------- |
| bin | string | Yes  | The path to the application. If this file doesn't exist, the application will not be registered. |
| type | string | Yes  | The type of application this is. <ul><li>`"background"`: This application runs in the background and does not display anything on the screen.</li><li>`"foreground"`: This application runs in the foreground and must be paused when it's not the active application.</li><li>`"backgroundable"`: This application runs in both the foreground and the background and supports being notified with `SIGUSR1` and `SIGUSR2` when being swapped between the two states by the user.</li></ul>
| flags | string array  | No  | An array of flags for the application.<ul><li>`"hidden"`: Do not display this application to the user.</li><li>`"autoStart"`: Start this application automatically when tarnish starts up. Should only be used on applications with a type of `"backgroundable"` or `"background"`.</li><li>`"chroot"`: Run this application in a chroot.</li><li>`"system"`: This is a system application and cannot be removed by the user. This is set by default as applications using an application registration file are intended to be removed by a package manager.</li></ul> |
| displayName | string  | No  | The human readable name to display to the user. |
| description | string  | No  | Description of the app meant to be displayed to the user. |
| icon | string  | No  | Path to an image file to use as the icon for this application. |
| user | string | No  | User to run this application as. Default is `root`. |
| group | string | No  | Group to run this application in. Default is `root`. |
| workingDirectory | string | No  | Directory to set as the current working directory of the application. Default is `/`. |
| directories | string array | No  | When an application is running in a chroot, also map these directories into the chroot with read/write privileges. |
| permissions | string array | No  | API permissions to grant this application. Without these, any calls to the API will be refused or return incorrect results.<ul><li>`"permissions"`: Application can modify applications settings/permissions in the Apps API.</li><li>`"apps"`: Apps API access</li><li>`"notification"`: Notification API access</li><li>`"power"`: Power API access</li><li>`"screen"`: Screen API access</li><li>`"system"`: System API access</li><li>`"wifi"`: Wifi API access</li></ul> |
| environment | string map | No  | Extra environment variables to set before running the application. |
| events | string map | No  | Custom commands to run on an event.<ul><li>`"resume"`: Run when the application is resumed</li><li>`"pause"`: Run when the application is paused</li><li>`"stop"`: Run when the application is stopped</li></ul> |