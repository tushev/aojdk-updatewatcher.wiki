## Basic app algorithm

When `AJUpdateWatcher.exe` is started, it performs the following steps:

1. Check for scheduled task-related command line option, like `-deletetask`. Execute them if present, exit immediately after (no further steps).
2. Check/try upgrading own settings from the previous versions
3. Check for self (`AJUpdateWatcher`) updates. If there is an update and user agrees - proceed with it (leave this list).
4. Load local settings, list of installations etc. Show disclaimers etc.
5. If app considers itself as 'not configured' or there is `-config` parameter - open Configuration window (leave this list).
6. Otherwise, perform a check for updates for a list of configured AdoptOpenJDK installations:
   1. If there are AdoptOpenJDK updates => Show them to the user
   2. If there is no updates:
      1. On the first run *or on start menu shortcut (since 2.0.1.0)* => Show message that there are no updates
      2. On the second and further invocations *(or on start menu shortcut, pre-2.0.1.0)* => Silently terminate

So, if you click on the `.exe` and nothing happens - this is OK, this is not a bug. It means that the app went through the following steps: `1 → 6 → ii → b`. There were no updates, and there are no other messages to show, so nothing is shown.

