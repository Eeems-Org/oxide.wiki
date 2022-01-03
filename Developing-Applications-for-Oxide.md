API
===

You can find the DBus API Specification [here](https://gist.github.com/Eeems/728d4ec836b156d880ce521ab50e5d40#file-01-overview-md). While this was the initial specification that was used for development, the actual implementation may not have been completely faithful to it due to technical issues that had to be resolved. You can find the technical DBus specification [https://github.com/Eeems/oxide/tree/master/interfaces](here), and examples of it's consumption in some of the embedded applications (e.g. [fret](https://github.com/Eeems/oxide/tree/master/applications/screenshot-tool))

Further reading:

* https://eeems.website/writing-a-simple-oxide-application/
* https://dbus.freedesktop.org/doc/dbus-specification.html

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

| Name           | Specification                                             | Description                                                  |
| -------------- | --------------------------------------------------------- | ------------------------------------------------------------ |
| tarnishPid     | `INT32` property (read)                                   | The PID of the system service. This is useful if you need to ack `SIGUSR1` or `SIGUSR2` signals. |
| apiAvailable   | signal<br/>- (out) api `OBJECT_PATH`                      | Signal sent when an API has been successfully requested by something. |
| apiUnavailable | signal<br/>- (out) api `OBJECT_PATH`                      | Signal sent when an API is no longer available.<br/>This can happen for one of the following reasons:<br/>  1. All applications that have requested the API have released it (or exited).<br/>  2. Tarnish is shutting down and releasing all the APIs manually<br/> |
| aboutToQuit    | signal                                                    | Signal sent when tarnish is about to exit. This allows background applications to gracefully exit. |
| requestAPI     | method<br/>- (in) name `STRING`<br/>- (out) `OBJECT_PATH` | Request access to an API.<br/>Refused requests will return an `OBJECT_PATH` of `/`.<br/>Successful requests will return the `OBJECT_PATH` to the D-Bus interface for the API. |
| releaseAPI     | method<br/>- (in) name `STRING`                           | Release your request for access to an API. <br/>This allows Tarnish to unregister the API if nothing is using it. |
| APIs           | method<br/>- (out) `ARRAY{STRING OBJECT_PATH}`            | Request the list of available APIs on the system.            |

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



| Name                    | Specification                                                | Description                                                  |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| startupApplication      | `OBJECT_PATH` property (read/write)                          | The default application to display after the user has logged in.<br />Also known as the launcher. |
| lockscreenApplication   | `OBJECT_PATH` property (read/write)                          | The lock screen application in use.                          |
| applications            | `ARRAY{STRING OBJECT_PATH}` property (read)                  | The list of all the applications registered with tarnish.    |
| previousApplications    | `ARRAY{STRING}` property (read)                              | List of previous applications that have been opened.<br />This list drives the `previousApplication` method. |
| currentApplication      | `OBJECT_PATH` property (read)                                | The currently running foreground application.                |
| runningApplications     | `ARRAY{STRING OBJECT_PATH}` property (read)                  | The list of currently running applications.<br />The includes all the running background, and paused foreground applications. |
| pausedApplications      | `ARRAY{STRING OBJECT_PATH}` property (read)                  | The list of paused foreground applications.                  |
| applicationRegistered   | signal<br/>- (out) `OBJECT_PATH`                             | Signal sent when a new application is registered with tarnish. |
| applicationLaunched     | signal<br/>- (out) `OBJECT_PATH`                             | Signal sent when an application has been launched.           |
| applicationUnregistered | signal<br/>- (out) `OBJECT_PATH`                             | Signal sent when an application has been removed from tarnish. |
| applicationPaused       | signal<br/>- (out) `OBJECT_PATH`                             | Signal sent when an application has been paused.             |
| applicationResumed      | signal<br/>- (out) `OBJECT_PATH`                             | Signal sent when an application has been resumed.            |
| applicationExited       | signal<br/>- (out) `OBJECT_PATH`<br/>- (out) `INT32`         | Signal sent when an application has exited.<br />The second output parameter contains the exit code. |
| openDefaultApplication  | method                                                       | Launch or resume the application defined by `startupApplication` |
| openTaskManager         | method                                                       | Launch or resume the process manager.                        |
| openLockScreen          | method                                                       | Launch or resume the application defined by `lockscreenApplication` |
| registerApplication     | method<br/>-  (in) properties `ARRAY{STRING VARIANT}`<br/>-  (out) `OBJECT_PATH` | Register a new application with tarnish.                     |
| unregisterApplication   | method<br/>-  (in) path `OBJECT_PATH`                        | Remove an application from tarnish.                          |
| reload                  | method                                                       | Reload applications registered with tarnish from disk.       |
| getApplicationPath      | method<br/>- (in) name `STRING`<br/>- (out) `OBJECT_PATH`    | Returns the D-Bus path for an application based on it's name.<br />Will return `/` if the application does not exist. |
| previousApplication     | method<br/>- (out) `BOOLEAN`                                 | Launch or resume the previous application from `previousApplications`.<br />Will also remove the application from the list. |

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
    qDebug() << "Requesting apps API...";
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



### Application Object

| Name                    | Specification                                          | Description                                                  |
| ----------------------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| name                    | `STRING` property (read)                               | Unique name used to reference the application.               |
| processId               | `INT32` property (read)                                | Process Id of the application if it's running.<br />Will return `0` if the application is not running. |
| permissions             | `ARRAY STRING` property (read/write)                   | List of permissions that the process has.                    |
| displayName             | `STRING` property (read/write)                         | Name for the application to display to the user.             |
| description             | `STRING` property (read/write)                         | Description of the application.                              |
| bin                     | `STRING` property (read)                               | Path to the binary file used to launch the application.      |
| onPause                 | `STRING` property (read/write)                         | Simple script to run when pausing the application.           |
| onResume                | `STRING` property (read/write)                         | Simple script to run when resuming the application.          |
| onStop                  | `STRING` property (read/write)                         | Simple script to run when stopping the application.          |
| autoStart               | `BOOLEAN` property (read/write)                        | If this application should be automatically started when tarnish starts up. |
| type                    | `INT32` property (read)                                | Type of application.<br />- `0` Foreground application<br />- `1` Background application<br />- `2` Backgroundable application |
| state                   | `INT32` property (read)                                | Current state of the application.<br />- `0` Inactive<br />- `1` Application is in the Foreground<br />- `2` Application is in the Background<br />- `3` Application is paused |
| systemApp               | `BOOLEAN` property (read)                              | If this application is a system app or not.                  |
| hidden                  | `BOOLEAN` property (read)                              | If this application should be hidden from the user on any UI. |
| icon                    | `STRING` property (read/write)                         | Path to the icon used to represent this application.         |
| environment             | `ARRAY{STRING STRING}` property (read)                 | Map of environment variables to set for the process.         |
| workingDirectory        | `STRING` property (read/write)                         | Directory to set as the current working directory for the application. |
| chroot                  | `BOOLEAN` property (read)                              | If this application should be run in a chroot or not.        |
| user                    | `STRING` property (read)                               | User the application will be run as.                         |
| group                   | `STRING` property (read)                               | Group the application will be run as.                        |
| directories             | `ARRAY STRING` property (read/write)                   | Directories mapped into the chroot as read/write.            |
| launched                | signal                                                 | Signal sent when the application starts.                     |
| paused                  | signal                                                 | Signal sent when the application is paused.                  |
| resumed                 | signal                                                 | Signal sent when the application is resumed.                 |
| unregistered            | signal                                                 | Signal sent when the application is removed from tarnish.    |
| exited                  | signal<br />- (out) `INT32`                            | Signal sent when the application exits.<br />First signal parameter is the exit code of the application. |
| permissionsChanged      | signal<br />- (out) `ARRAY STRING`                     | Signal sent when the permissions of the application changes. |
| displayNameChanged      | signal<br />- (out) `STRING`                           | Signal sent when the displayName of the application changes. |
| onPauseChanged          | signal<br />- (out) `STRING`                           | Signal sent when the onPause of the application changes.     |
| onResumeChanged         | signal<br />- (out) `STRING`                           | Signal sent when the onResume of the application changes.    |
| onStopChanged           | signal<br />- (out) `STRING`                           | Signal sent when the onStop of the application changes.      |
| autoStartChanged        | signal<br />- (out) `BOOLEAN`                          | Signal sent when autoStart for the application chagnes.      |
| iconChanged             | signal<br />- (out) `STRING`                           | Signal sent when the icon of the application changes.        |
| environmentChanged      | signal<br />- (out) `ARRAY STRING`                     | Signal sent when the environment of the application changes. |
| workingDirectoryChanged | signal<br />- (out) `STRING`                           | Signal sent when the working directory of the application changes. |
| directoriesChanged      | signal<br />- (out) `ARRAY STRING`                     | Signal sent when the directories of the application changes. |
| launch                  | method                                                 | Launch or resume the application.                            |
| pause                   | method                                                 | Pause the application.<br />If the application is backgroundable it will be moved into the background. |
| resume                  | method                                                 | Resume an application.<br />If the application is backgroundable and in the background it will be moved into the foreground. |
| stop                    | method                                                 | Stop the application.                                        |
| unregister              | method                                                 | Remove the application from tarnish.                         |
| setEnvironment          | method<br />- (in) environment `ARRAY{STRING VARIANT}` | Change the environment of the application.<br />Changes will be applied after the application restarts. |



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
    qDebug() << "Requesting apps API...";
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



## Notification API

| Name                 | Specification                                                | Description                                                  |
| -------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| allNotifications     | `ARRAY OBJECT_PATH` property (read)                          | List of all current applications.                            |
| unownedNotifications | `ARRAY OBJECT_PATH` property (read)                          | List of all applications where the owning application is no longer running. |
| notificationAdded    | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a notification has been added.              |
| notificationRemoved  | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a notification has been removed.            |
| notificationChanged  | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a notification has been modified.           |
| add                  | method<br />- (in) identifier `STRING`<br />- (in) application `STRING`<br />- (in) text `STRING`<br />- (in) icon `STRING`<br />- (out) `OBJECT_PATH` | Add a new notification.<br />If the application doesn't have permission to add the notification, or it fails to be added it will return `/`. |
| take                 | method<br />- (in) identifier `STRING`<br />- (out) `BOOLEAN` | Take ownership of a notification.                            |
| notifications        | method<br />- (out) `ARRAY OBJECT_PATH`                      | List of all notifications owned by the current application.  |
| get                  | method<br />- (in) identifier `STRING`<br />- (out) `OBJECT_PATH` | Get the object path for a notification based on it's identifier. |

#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "notificationapi_interface.h"
#include "notification_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char *argv[]){
    Q_UNUSED(argc);
    Q_UNUSED(argv);

    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting notification API...";
    QDBusObjectPath path = api.requestAPI("notification");
    if(path.path() == "/"){
        qDebug() << "Unable to get notification API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the notification API!";

    Notifications notifications(OXIDE_SERVICE, path.path(), bus);
    qDebug() << "Notificaitons:" << notifications.allNotifications();
    return EXIT_SUCCESS;
}
```

```bash
#!/bin/bash
echo -n "Notifications: "
rot notification get notifications | jq
```



### Notification Object

| Name        | Specification                               | Description                                                  |
| ----------- | ------------------------------------------- | ------------------------------------------------------------ |
| identifier  | `STRING` property (read)                    | Unique identifier for the notification.                      |
| application | `STRING` property (read/write)              | Name of the application that owns this notification.         |
| text        | `STRING` property (read/write)              | Text of the notification.                                    |
| icon        | `STRING` property (read/write)              | Icon used for the notification.                              |
| changed     | signal<br />- (out) `ARRAY{STRING VARIANT}` | Signal sent when something on the notification has changed.<br />The first output property contains a map of changed properties and their values. |
| removed     | signal                                      | Signal sent when this notification has been removed.         |
| displayed   | signal                                      | Signal sent when this notification has been displayed.       |
| clicked     | signal                                      | Signal sent when this notification has been clicked.         |
| display     | method                                      | Display the notification to the user.<br />This will interrupt what the user is doing to display the text on the bottom left corner. |
| remove      | method                                      | Remove the notification.                                     |
| click       | method                                      | Emit the `clicked` signal on the notification so that the owning application can handle the click. |

#### Example Usage

```cpp
#include <QUuid>
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "notificationapi_interface.h"
#include "notification_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char *argv[]){
    Q_UNUSED(argc);
    Q_UNUSED(argv);

    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting notification API...";
    QDBusObjectPath path = api.requestAPI("notification");
    if(path.path() == "/"){
        qDebug() << "Unable to get notification API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the notification API!";

    Notifications notifications(OXIDE_SERVICE, path.path(), bus);
    auto guid = QUuid::createUuid().toString();
    qDebug() << "Adding notification" << guid;
    path = notifications.add(guid, "codes.eeems.fret", "Hello world!", "");
    if(path.path() == "/"){
        qDebug() << "Failed to add notification";
        return EXIT_FAILURE;
    }

    Notification notification(OXIDE_SERVICE, path.path(), bus);
    qDebug() << "Displaying notification" << guid;
    notification.display().waitForFinished();
    notification.remove();
    return EXIT_SUCCESS;
}
```

```bash
#!/bin/bash
uuid=$(cat /proc/sys/kernel/random/uuid)
path=$(rot notification call add \
        "QString:\"$uuid\"" \
        'QString:"sample-application"' \
        'QString:"Hello world!"' \
        'QString:""' \
	| jq -cr \
	| sed 's|/codes/eeems/oxide1/||'
)
echo "Displaying notification $uuid"
rot --object Notification:$path notification call display
rot --object Notification:$path notification call remove
```

## Power API

| Name                      | Specification                 | Description                                                  |
| ------------------------- | ----------------------------- | ------------------------------------------------------------ |
| state                     | `INT32` property (read/write) | Currently requested power state. Possible values:<br />- `0` Normal<br />- `1` Power Saving |
| batteryState              | `INT32` property (read)       | Current battery state.<br />- `0` Unknown<br />- `1` Charging<br />- `2` Discharging<br />- `3` Not Present |
| batteryLevel              | `INT32` property (read)       | Current battery percentage.                                  |
| batteryTemperature        | `INT32` property (read)       | Current battery temperature in Celsius.                      |
| chargerState              | `INT32` property (read)       | Current charger state.<br />- `0` Unknown<br />- `1` Connected<br />- `2` Not Connected |
| stateChanged              | signal<br />- (out) `INT32`   | Signal sent when the requested power state has changed.      |
| batteryStateChanged       | signal<br />- (out) `INT32`   | Signal sent when the battery state has changed.              |
| batteryLevelChanged       | signal<br />- (out) `INT32`   | Signal sent when the battery level has changed.              |
| batteryTemperatureChanged | signal<br />- (out) `INT32`   | Signal sent when the battery temperature has changed.        |
| chargerStateChanged       | signal<br />- (out) `INT32`   | Signal sent when the charger state has changed.              |
| batteryWarning            | signal                        | Signal sent when a battery warning has been detected.        |
| batteryAlert              | signal                        | Signal sent when a battery alert has been detected.          |
| chargerWarning            | signal                        | Signal sent when a charger warning has been detected.        |

#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "powerapi_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    QCoreApplication app(argc, argv);

    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting power API...";
    QDBusObjectPath path = api.requestAPI("power");
    if(path.path() == "/"){
        qDebug() << "Unable to get power API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the power API!";

    Power power(OXIDE_SERVICE, path.path(), bus);
    qDebug() << "Logging battery level:";
    qDebug() << power.batteryLevel();
    QObject::connect(&power, &Power::batteryLevelChanged, [](int batteryLevel){
        qDebug() << batteryLevel;
    });
    return app.exec();
}
```

```bash
#!/bin/bash
echo "Logging battery level:"
rot power get batteryLevel
rot power listen batteryLevelChanged
```



## Screen API

| Name                | Specification                                                | Description                                |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------ |
| screenshots         | `ARRAY OBJECT_PATH` property (read)                          | Get the list of screenshots on the device. |
| screenshotAdded     | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a screenshot is added.    |
| screenshotRemoved   | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a screenshot is removed.  |
| screenshotModified  | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a screenshot is modified. |
| addScreenshot       | method<br />- (in) blob `ARRAY BYTE`<br />- (out) `OBJECT_PATH` | Add a screenshot taken by an application.  |
| drawFullScreenImage | method<br />- (in) path `STRING`<br />- (out) `BOOLEAN`      | Draw an image to the screen.               |
| screenshot          | method<br />- (out) `OBJECT_PATH`                            | Take a screenshot.                         |

#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "screenapi_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    Q_UNUSED(argc);
    Q_UNUSED(argv);

    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting screen API...";
    QDBusObjectPath path = api.requestAPI("screen");
    if(path.path() == "/"){
        qDebug() << "Unable to get screen API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the screen API!";

    Screen screen(OXIDE_SERVICE, path.path(), bus);
    path = screen.screenshot();
    if(path.path() == "/"){
        qDebug() << "Screenshot failed";
    }else{
        qDebug() << "Screenshot taken";            
    }
    return EXIT_SUCCESS;
}
```

```bash
#!/bin/bash
echo -n "Screenshot "
if [ $(rot screen call screenshot | jq -cr) = "/" ]; then
	echo "failed"
else
	echo "taken"
fi
```

### Screenshot

| Name     | Specification                      | Description                                  |
| -------- | ---------------------------------- | -------------------------------------------- |
| blob     | `ARRAY BYTE` property (read/write) | The blob data of the screenshot.             |
| path     | `STRING` property (read)           | The path to the screenshot on disk.          |
| modified | signal                             | Signal sent when the screenshot is modified. |
| removed  | signal                             | Signal sent when the screenshot is removed.  |
| remove   | method                             | Remove the screenshot from the device.       |

#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "screenapi_interface.h"
#include "screenshot_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    Q_UNUSED(argc);
    Q_UNUSED(argv);

    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting screen API...";
    QDBusObjectPath path = api.requestAPI("screen");
    if(path.path() == "/"){
        qDebug() << "Unable to get screen API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the screen API!";

    Screen screen(OXIDE_SERVICE, path.path(), bus);
    for(auto path : screen.screenshots()){
        Screenshot(OXIDE_SERVICE, path.path(), bus).remove().waitForFinished();
    }
    qDebug() << "Screenshots removed";
    return EXIT_SUCCESS;
}
```

```bash
#!/bin/bash
rot screen get screenshots \
	| jq -cr 'values | join("\n")' \
	| sed 's|/codes/eeems/oxide1/||' \
	| xargs -rI {} rot --object Screenshot:{} screen call remove
echo "Screenshots removed"
```

## System API

| Name                     | Specification                 | Description                                                  |
| ------------------------ | ----------------------------- | ------------------------------------------------------------ |
| autoSleep                | `INT32` property (read/write) | Number of minutes of inactivity before the system suspends automatically.<br />If it's set to `0` auto sleep is disabled. |
| sleepInhibited           | `BOOLEAN` property (read)     | If system suspend is inhibited or not.                       |
| powerOffInhibited        | `BOOLEAN` property (read)     | If power off is inhibited or not.                            |
| leftAction               | signal                        | Signal sent when a long press on the left button happens.    |
| homeAction               | signal                        | Signal sent when a long press on the home button happens.    |
| rightAction              | signal                        | Signal sent when a long press on the right button happens.   |
| powerAction              | signal                        | Signal sent when a long press on the right button happens.   |
| sleepInhibitedChanged    | signal<br />- (out) `BOOLEAN` | Signal sent when sleepInhibited changes.                     |
| powerOffInhibitedChanged | signal<br />- (out) `BOOLEAN` | Signal sent when powerOffInhibited changes.                  |
| autoSleepChanged         | signal<br />- (out) `BOOLEAN` | Signal sent when autoSleep changes.                          |
| deviceSuspending         | signal                        | Signal sent when system is entering a suspended state.<br />Applications can use this signal to run cleanup code before the system suspends. |
| deviceResuming           | signal                        | Signal sent when the system is resuming from sleep.<br />Applications can use this signal to reinitialise after the system suspends. |
| suspend                  | method                        | Attempt to suspend the system.                               |
| powerOff                 | method                        | Attempt to power off the system.                             |
| reboot                   | method                        | Attempt to reboot the system.                                |
| activity                 | method                        | Reset the auto sleep timer.<br />Applications should use this to track user activity that can't be normally tracked through interaction with the touchscreen, pen, or buttons. |
| inhibitSleep             | method                        | Block system sleep from happening until uninhibitSleep is called, or the application exits. |
| uninhibitSleep           | method                        | Unblock system sleep.                                        |
| inhibitPowerOff          | method                        | Block system shutdown or reboot from happening until uninhibitSleep is called, or the application exits. |
| uninhibitPowerOff        | method                        | Unblock system shutdown and reboot.                          |

#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "systemapi_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    QCoreApplication app(argc, argv);

    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting system API...";
    QDBusObjectPath path = api.requestAPI("system");
    if(path.path() == "/"){
        qDebug() << "Unable to get system API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the system API!";

    System system(OXIDE_SERVICE, path.path(), bus);
    QObject::connect(&system, &System::leftAction, []{
        qDebug() << "Left button long pressed";
        qApp->exit();
    });
    return app.exec();
}
```

```bash
#!/bin/bash
rot --once system listen leftAction
echo "Left button long pressed!"
```

## Wifi API

This API interacts with the wpa_supplicant D-Bus API. You can find more context here: https://w1.fi/wpa_supplicant/devel/dbus.html

| Name             | Specification                                                | Description                                                  |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| state            | `INT32` property (read)                                      | Get the current wifi state.<br />- `0` Unknown<br />- `1` Off<br />- `2` Disconnected<br />- `3` Offline<br />- `4` Online |
| bSSs             | `ARRAY OBJECT_PATH` property (read)                          | The list of known Basic Service Sets.                        |
| link             | `INT32` property (read)                                      | Link quality of the current connection as a percentage (rM1 only). |
| rssi             | `INT32` property (read)                                      | Link quality of the current connection in dBm.               |
| network          | `OBJECT_PATH` property (read)                                | Currently connected network.<br />Will return `/` if no network is connected. |
| networks         | `ARRAY OBJECT_PATH` property (read)                          | List of known Networks.                                      |
| scanning         | `BOOLEAN` property (read)                                    | If the device is currently scanning for networks.            |
| stateChanged     | signal<br />- (out) `INT32`                                  | Signal sent when the wifi state changes.                     |
| linkChanged      | signal<br />- (out) `INT32`                                  | Signal sent when the wifi link quality changes.              |
| networkAdded     | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a Network is added.                         |
| networkRemoved   | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a Network is removed.                       |
| networkConnected | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a Network has been connected to.            |
| disconnected     | signal                                                       | Signal sent when the device is disconnected from the current network. |
| bssFound         | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a BSS is found.                             |
| bssRemoved       | signal<br />- (out) `OBJECT_PATH`                            | Signal sent when a BSS expires from the cache.               |
| scanningChanged  | signal<br />- (out) `BOOLEAN`                                | Signal sent when scanning state changes.                     |
| enable           | method<br />- (out) `BOOLEAN`                                | Enable wifi.<br />Will return if it was successful or not.   |
| disable          | method                                                       | Disable wifi.                                                |
| addNetwork       | method<br />- (in) ssid `STRING`<br />- (in) properties `ARRAY{STRING VARIANT}`<br />- (out) `OBJECT_PATH` | Add a Network that can be connected to.                      |
| getNetwork       | method<br />- (in) properties `ARRAY{STRING VARIANT}`<br />- (out) `OBJECT_PATH` | Get a Network that matches all the supplied properties.      |
| getBSS           | method<br />- (in) properties `ARRAY{STRING VARIANT}`<br />- (out) `OBJECT_PATH` | Get a BSS that matches all the supplied properties.          |
| scan             | method<br />- (in) active `BOOLEAN`                          | Scan for networks.<br />If the first argument is `true`, this will be an active scan.<br />The first argument defaults to `false`. |
| reconnect        | method                                                       | Reconnect to a known Network.                                |
| reassosiate      | method                                                       | Reassosiate with the currently connected Network.            |
| disconnect       | method                                                       | Disconnect from the current Network.                         |
| flushBSSCache    | method<br />- (in) age `UINT32`                              | Flush all BSS items from the cache older than a certain age.<br />If age is `0`, all BSS items will be removed. |
| addBlob          | method<br />- (in) name `STRING`<br />- (in) blob `ARRAY BYTE` | Add a blob to the wireless interface.                        |
| removeBlob       | method<br />- (in) name `STRING`                             | Remove a blob from the wireless interface.                   |
| getBlob          | method<br />- (in) name `STRING`<br />- (out) `ARRAY BYTE`   | Get a blob from the wireless interface.                      |

#### Example Usage

```cpp
#include "dbussettings.h"
#include "dbusservice_interface.h"
#include "wifiapi_interface.h"

using namespace codes::eeems::oxide1;

int main(int argc, char* argv[]){
    QCoreApplication app(argc, argv);

    auto bus = QDBusConnection::systemBus();
    General api(OXIDE_SERVICE, OXIDE_SERVICE_PATH, bus);
    qDebug() << "Requesting wifi API...";
    QDBusObjectPath path = api.requestAPI("wifi");
    if(path.path() == "/"){
        qDebug() << "Unable to get wifi API";
        return EXIT_FAILURE;
    }
    qDebug() << "Got the wifi API!";

    Wifi wifi(OXIDE_SERVICE, path.path(), bus);
    qDebug() << "Monitoring wifi state";
    QObject::connect(&wifi, &Wifi::stateChanged, [](int state){
        qDebug() << state;
    });
    return app.exec();
}
```

```bash
#!/bin/bash
echo "Monitoring wifi state"
rot wifi listen state
```

### BSS

| Name              | Specification                             | Description                                                  |
| ----------------- | ----------------------------------------- | ------------------------------------------------------------ |
| bssid             | `STRING` property (read)                  | Basic Service Set Identifier                                 |
| ssid              | `STRING` property (read)                  | Service Set Identifier                                       |
| privacy           | `BOOLEAN` property (read)                 | Indicates if the BSS supports privacy                        |
| frequency         | `UINT16` property (read)                  | Frequency n MHz                                              |
| network           | `OBJECT_PATH` property (read)             | Network for this BSS.<br />`/` if there is no Network.       |
| key_mgmt          | `ARRAY STRING` property (read)            | Key management suite.                                        |
| removed           | signal                                    | Signal sent when the BSS is removed from the cache.          |
| propertiesChanged | signal<br />- (out) `ARRAY{STRING VALUE}` | Signal sent when properties change on the BSS.               |
| connect           | method<br />- (out) `OBJECT_PATH`         | Attempt to connect to a BSS.<br />Returns the `OBJECT_PATH` for the network.<br />If none exists a new network will be created, assuming a blank password. |



### Network

| Name              | Specification                                 | Description                                                  |
| ----------------- | --------------------------------------------- | ------------------------------------------------------------ |
| enabled           | `BOOLEAN` property (read/write)               | If this network is enabled or not.<br />If it's not enable wpa_supplicant will not try to connect to it. |
| ssid              | `STRING` property (read)                      | Service Set Identifier                                       |
| bSSs              | `ARRAY OBJECT_PATH` property (read)           | Basic Service Sets for this Network.                         |
| password          | `STRING` property (read/write)                | Password used to connect to this Network.                    |
| protocol          | `STRING` property (read/write)                | Protocol used to communicate with this network.<br />- `psk`<br />- `eap`<br />- `sae` |
| properties        | `ARRAY{STRING VARIANT}` property (read)/write | Properties of the configured network.<br />Dictionary contains entries from "network" block of wpa_supplicant configuration file. |
| stateChanged      | signal<br />- (out) `BOOLEAN`                 | Signal sent when the enabled property changes.               |
| propertiesChanged | signal<br />- (out) `ARRAY{STRING VARIANT}`   | Signal sent when the properties of the Network change.       |
| connected         | signal                                        | Signal sent when the device connects to the Network.         |
| disconnected      | signal                                        | Signal sent when the device disconnects to the Network.      |
| removed           | signal                                        | Signal sent when the Network is removed.                     |
| connect           | method                                        | Attempt to connect to the Network.                           |
| remove            | method                                        | Remove the Network.                                          |




Oxide Application Registration Specification
============================================

Oxide application registration files are used to indicate to the Oxide system service (tarnish) that an application is installed on the system. It's meant to facilitate package managers adding applications and having them show up in the launcher while tarnish is not running. These files must have a file extension of `oxide` and must be located in `/opt/usr/share/applications`. The file format is currently JSON. Below is an example file:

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

| Property         | Type         | Required | Description                                                  |
| ---------------- | ------------ | -------- | ------------------------------------------------------------ |
| bin              | string       | Yes      | The path to the application. If this file doesn't exist, the application will not be registered. |
| type             | string       | Yes      | The type of application this is. <ul><li>`"background"`: This application runs in the background and does not display anything on the screen.</li><li>`"foreground"`: This application runs in the foreground and must be paused when it's not the active application.</li><li>`"backgroundable"`: This application runs in both the foreground and the background and supports being notified with `SIGUSR1` and `SIGUSR2` when being swapped between the two states by the user.</li></ul> |
| flags            | string array | No       | An array of flags for the application.<ul><li>`"hidden"`: Do not display this application to the user.</li><li>`"autoStart"`: Start this application automatically when tarnish starts up. Should only be used on applications with a type of `"backgroundable"` or `"background"`.</li><li>`"chroot"`: Run this application in a chroot.</li><li>`"system"`: This is a system application and cannot be removed by the user. This is set by default as applications using an application registration file are intended to be removed by a package manager.</li></ul> |
| displayName      | string       | No       | The human readable name to display to the user.              |
| description      | string       | No       | Description of the app meant to be displayed to the user.    |
| icon             | string       | No       | Path to an image file to use as the icon for this application. |
| user             | string       | No       | User to run this application as. Default is `root`.          |
| group            | string       | No       | Group to run this application in. Default is `root`.         |
| workingDirectory | string       | No       | Directory to set as the current working directory of the application. Default is `/`. |
| directories      | string array | No       | When an application is running in a chroot, also map these directories into the chroot with read/write privileges. |
| permissions      | string array | No       | API permissions to grant this application. Without these, any calls to the API will be refused or return incorrect results.<ul><li>`"permissions"`: Application can modify applications settings/permissions in the Apps API.</li><li>`"apps"`: Apps API access</li><li>`"notification"`: Notification API access</li><li>`"power"`: Power API access</li><li>`"screen"`: Screen API access</li><li>`"system"`: System API access</li><li>`"wifi"`: Wifi API access</li></ul> |
| environment      | string map   | No       | Extra environment variables to set before running the application. |
| events           | string map   | No       | Custom commands to run on an event.<ul><li>`"resume"`: Run when the application is resumed</li><li>`"pause"`: Run when the application is paused</li><li>`"stop"`: Run when the application is stopped</li></ul> |