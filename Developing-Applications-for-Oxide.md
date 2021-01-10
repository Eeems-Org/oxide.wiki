API
===

You can find the DBus API Specification [here](https://gist.github.com/Eeems/728d4ec836b156d880ce521ab50e5d40#file-01-overview-md). While this was the initial specification that was used for development, the actual implementation may not have been completely faithful to it due to technical issues that had to be resolved. You can find the technical DBus specification [https://github.com/Eeems/oxide/tree/master/interfaces](here), and examples of it's consumption in some of the embedded applications (e.g. [fret](https://github.com/Eeems/oxide/tree/master/applications/screenshot-tool))

Further reading: https://dbus.freedesktop.org/doc/dbus-specification.html

Options for interacting with the API
------------------------------------

There are a number of options for interacting with the API.

  1. Using the `rot` command line tool.
  2. Generating classes using the automatic interface xml files.
  3. Making calls using dbus-send.
  4. Making D-Bus calls manually in your language of choice.

For the purposes of this documentation we will document using `rot` as well as using Qt generated classes.

General API
-----------

The general API is the main entrypoint into the rest of the API. It is unavailable for scripting through `rot`, as `rot` abstracts all usage of the API away.

| Name           | Specification                                               | Description                                                  |
| -------------- | ----------------------------------------------------------- | ------------------------------------------------------------ |
| tarnishPid     | `INT32` property (read)                                     | The PID of the system service. This is useful if you need to ack `SIGUSR1` or `SIGUSR2` signals. |
| apiAvailable   | signal<br/>   (out) api `OBJECT_PATH`                       | Signal sent when an API has been successfully requested by something. |
| apiUnavailable | signal<br/>   (out) api `OBJECT_PATH`                       | Signal sent when an API is no longer available.<br/>This can happen for one of the following reasons:<br/>  1. All applications that have requested the API have released it (or exited).<br/>  2. Tarnish is shutting down and releasing all the APIs manually<br/> |
| aboutToQuit    | signal                                                      | Signal sent when tarnish is about to exit. This allows background applications to gracefully exit. |
| requestAPI     | method<br/>   (in) name `STRING`<br/>   (out) `OBJECT_PATH` | Request access to an API.<br/>Refused requests will return an `OBJECT_PATH` of `/`.<br/>Successful requests will return the `OBJECT_PATH` to the D-Bus interface for the API. |
| releaseAPI     | method<br/>   (in) name `STRING`                            | Release your request for access to an API. <br/>This allows Tarnish to unregister the API if nothing is using it. |
| APIs           | method<br/>   (out) `ARRAY{STRING OBJECT_PATH}`             | Request the list of available APIs on the system.            |

### Example Usage:

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "systemapi_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    Q_UNUSED(argc);
    Q_UNUSED(argv);
    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Tarnish PID:" << api.tarnishPid();
    qDebug() << "Requesting system API...";
    QDBusObjectPath path = api.requestAPI("system");
    if(path.path() == "/"){
        qDebug() << "Unable to get system API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the system API!";
    qDebug() << "Releasing system API...";
    api.releaseAPI("system");
    return EXIT_SUCCESS;
}
```



## Apps API



| Name                    | Specification                                                | Description |
| ----------------------- | ------------------------------------------------------------ | ----------- |
| startupApplication      | `OBJECT_PATH` property (read/write)                          |             |
| lockscreenApplication   | `OBJECT_PATH` property (read/write)                          |             |
| applications            | `ARRAY{STRING OBJECT_PATH}` property (read)                  |             |
| previousApplications    | `ARRAY{STRING}` property (read)                              |             |
| currentApplication      | `OBJECT_PATH` property (read)                                |             |
| runningApplications     | `ARRAY{STRING OBJECT_PATH}` property (read)                  |             |
| pausedApplications      | `ARRAY{STRING OBJECT_PATH}` property (read)                  |             |
| applicationRegistered   | signal<br/>  (out) `OBJECT_PATH`                             |             |
| applicationLaunched     | signal<br/>  (out) `OBJECT_PATH`                             |             |
| applicationUnregistered | signal<br/>  (out) `OBJECT_PATH`                             |             |
| applicationPaused       | signal<br/>  (out) `OBJECT_PATH`                             |             |
| applicationResumed      | signal<br/>  (out) `OBJECT_PATH`                             |             |
| applicationSignaled     | signal<br/>  (out) `OBJECT_PATH`                             |             |
| applicationExited       | signal<br/>  (out) `OBJECT_PATH`<br/>  (out) `INT32`         |             |
| openDefaultApplication  | method                                                       |             |
| openTaskManager         | method                                                       |             |
| openLockScreen          | method                                                       |             |
| registerApplication     | method<br/>   (in) properties `ARRAY{STRING VARIANT}`<br/>   (out) `OBJECT_PATH` |             |
| unregisterApplication   | method<br/>   (in) path `OBJECT_PATH`                        |             |
| reload                  | method                                                       |             |
| getApplicationPath      | method<br/>  (in) name `STRING`<br/>  (out) `OBJECT_PATH`    |             |
| previousApplication     | method<br/>  (out) `BOOLEAN`                                 |             |

#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "appsapi_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    Q_UNUSED(argc);
    Q_UNUSED(argv);
    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting system API...";
    QDBusObjectPath path = api.requestAPI("apps");
    if(path.path() == "/"){
        qDebug() << "Unable to get apps API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the apps API!";
    Apps appsApi(OXIDE_SERVICE, path.path(), bus);
    qDebug() << "Available applications" << appsApi.applications().keys();
    qDebug() << "Running applications" << appsApi.runningApplications().keys();
    return EXIT_SUCCESS;
}
```

```bash
#!/bin/bash
echo "Available applications"
rot apps get applications | jq 'keys'
echo "Running applications"
rot apps get runningApplications | jq 'keys'
```



### Application

| Name                    | Specification                                          | Description |
| ----------------------- | ------------------------------------------------------ | ----------- |
| name                    | `STRING` property (read)                               |             |
| processId               | `INT32` property (read)                                |             |
| permissions             | `ARRAY{STRING}` property (read/write)                  |             |
| displayName             | `STRING` property (read/write)                         |             |
| description             | `STRING` property (read/write)                         |             |
| bin                     | `STRING` property (read)                               |             |
| onPause                 | `STRING` property (read/write)                         |             |
| onResume                | `STRING` property (read/write)                         |             |
| onStop                  | `STRING` property (read/write)                         |             |
| autoStart               | `BOOLEAN` property (read/write)                        |             |
| type                    | `INT32` property (read)                                |             |
| state                   | `INT32` property (read)                                |             |
| systemApp               | `BOOLEAN` property (read)                              |             |
| hidden                  | `BOOLEAN` property (read)                              |             |
| icon                    | `STRING` property (read/write)                         |             |
| environment             | `ARRAY{STRING STRING}` property (read)                 |             |
| workingDirectory        | `STRING` property (read/write)                         |             |
| chroot                  | `BOOLEAN` property (read)                              |             |
| user                    | `STRING` property (read)                               |             |
| group                   | `STRING` property (read)                               |             |
| directories             | `ARRAY{STRING}` property (read/write)                  |             |
| launched                | signal                                                 |             |
| paused                  | signal                                                 |             |
| resumed                 | signal                                                 |             |
| unregistered            | signal                                                 |             |
| exited                  | signal<br />  (out) `INT32`                            |             |
| permissionsChanged      | signal<br />  (out) `ARRAY{STRING}`                    |             |
| displayNameChanged      | signal<br />  (out) `STRING`                           |             |
| onPauseChanged          | signal<br />  (out) `STRING`                           |             |
| onResumeChanged         | signal<br />  (out) `STRING`                           |             |
| onStopChanged           | signal<br />  (out) `STRING`                           |             |
| autoStartChanged        | signal<br />  (out) `BOOLEAN`                          |             |
| iconChanged             | signal<br />  (out) `STRING`                           |             |
| environmentChanged      | signal<br />  (out) `ARRAY{STRING}`                    |             |
| workingDirectoryChanged | signal<br />  (out) `STRING`                           |             |
| directoriesChanged      | signal<br />  (out) `ARRAY{STRING}`                    |             |
| launch                  | method                                                 |             |
| pause                   | method                                                 |             |
| resume                  | method                                                 |             |
| stop                    | method                                                 |             |
| unregister              | method                                                 |             |
| setEnvironment          | method<br />  (in) environment `ARRAY{STRING VARIANT}` |             |



#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "appsapi_interface.h"
#include "application_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    Q_UNUSED(argc);
    Q_UNUSED(argv);
    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting system API...";
    QDBusObjectPath path = api.requestAPI("apps");
    if(path.path() == "/"){
        qDebug() << "Unable to get apps API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the apps API!";
    Apps appsApi(OXIDE_SERVICE, path.path(), bus);
    path = appsApi.currentApplication();
    Application app(OXIDE_SERVICE, path.path(), bus);
    qDebug() << "Current application:" << app.displayName();
    return EXIT_SUCCESS;
}
```

```bash
#!/bin/bash
echo -n "Current application: "
rot apps get currentApplication \
  | jq -cr | sed 's|/codes/eeems/oxide1/||' \
  | xargs -I {} rot --object Application:{} apps get displayName \
  | jq -cr
```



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

| Property | Type   | Required | Description                                                  |
| -------- | ------ | -------- | ------------------------------------------------------------ |
| bin      | string | Yes      | The path to the application. If this file doesn't exist, the application will not be registered. |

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