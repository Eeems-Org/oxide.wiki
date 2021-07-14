# Using the CLI Tool (rot)
 - Usage from the command line only, run `rot --help` to see possible options. For more information on possible API values see the [dbus specification files](https://github.com/Eeems/oxide/tree/master/interfaces), the [high level API design](https://gist.github.com/Eeems/728d4ec836b156d880ce521ab50e5d40), or [[Developing Applications for Oxide|Developing-Applications-for-Oxide]]

## Usage
```shell
Usage: rot [options] api action
Oxide settings tool

Options:
  -h, --help             Displays help on commandline options.
  --help-all             Displays help including Qt specific options.
  -v, --version          Displays version information.
  -o, --object <object>  Object to act on, e.g.
                         Network:network/94d5caa2d4345ab7be5254dfb9678cd7
  --once                 Exit on the first signal when listening.

Arguments:
  api                    wifi
                         power
                         apps
                         system
                         screen
                         notification
  action                 get
                         set
                         listen
                         call
```

### Get
```shell
rot [options] api get name

Options:
  -o, --object <object>  Object to act on, e.g.
                         Network:network/94d5caa2d4345ab7be5254dfb9678cd7

Arguments:
  api                    wifi
                         power
                         apps
                         system
                         screen
                         notification
  name                   Property to get.

Example:

  rot power get batteryLevel
```

### Set
```shell
rot [options] api set name value

Options:
  -o, --object <object>  Object to act on, e.g.
                         Network:network/94d5caa2d4345ab7be5254dfb9678cd7

Arguments:
  api                    wifi
                         power
                         apps
                         system
                         screen
                         notification
  name                   Property to get.
  value                  Value to set the property to.

Example:

  rot system set autoSleep 5
```

### Listen
```shell
rot [options] api listen name

Options:
  -o, --object <object>  Object to act on, e.g.
                         Network:network/94d5caa2d4345ab7be5254dfb9678cd7
  --once                 Exit on the first signal when listening.

Arguments:
  api                    wifi
                         power
                         apps
                         system
                         screen
                         notification
  name                   Signal to listen to.

Example:

  rot --once system leftAction
```

### Call
```shell
rot [options] api call name arguments...

Options:
  -o, --object <object>  Object to act on, e.g.
                         Network:network/94d5caa2d4345ab7be5254dfb9678cd7

Arguments:
  api                    wifi
                         power
                         apps
                         system
                         screen
                         notification
  name                   Signal to listen to.
  arguments              Arguments to pass to the method using the following format: <QVariant>:<Value>. e.g. QString:Test

Example:

  rot screen call screenshot
```

## Examples of usage
These examples assume you have `jq` installed.

```bash
#!/bin/bash
# Get list of registered applications
rot apps get applications | jq 'keys'

# Get list of running applications
rot apps get runningApplications | jq 'keys'

# Get the display name of the current application
rot apps get currentApplication \
  | jq -cr | sed 's|/codes/eeems/oxide1/||' \
  | xargs -I {} rot --object Application:{} apps get displayName \
  | jq -cr

# Stop an application based on it's registration name
rot apps get applications \
  | jq -cr '."codes.eeems.fret"' | sed 's|/codes/eeems/oxide1/||' \
  | xargs -I {} rot --object Application:{} apps call stop

# Start an application based on it's registration name
rot apps get applications \
  | jq -cr '."xochitl"' | sed 's|/codes/eeems/oxide1/||' \
  | xargs -I {} rot --object Application:{} apps call launch

# Get list of notifications
rot notification get notifications | jq

# Add a notification
uuid=$(cat /proc/sys/kernel/random/uuid)
path=$(rot notification call add \
        "QString:\"$uuid\"" \
        'QString:"sample-application"' \
        'QString:"Hello world!"' \
        'QString:""' \
	| jq -cr \
	| sed 's|/codes/eeems/oxide1/||'
)

# Display the notification
rot --object Notification:$path notification call display

# Remove the notification
rot --object Notification$path notification call remove

# Get current battery percentage
rot power get batteryLevel

# Output whenever the battery percentage changes
rot power listen batteryLevelChanged

# Take a screenshot
[ $(rot screen call screenshot | jq -cr) = "/" ] && echo "Failed to take screenshot!"

# Remove all screenshots
rot screen get screenshots \
	| jq -cr 'values | join("\n")' \
	| sed 's|/codes/eeems/oxide1/||' \
	| xargs -rI {} rot --object Screenshot:{} screen call remove

# Wait for the leftAction (long press on left button, or swipe from left edge of screen)
rot --once system listen leftAction

# Log changes to wifi state
rot wifi listen state
```