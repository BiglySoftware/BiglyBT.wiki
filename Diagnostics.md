# BiglyBT stops responding

If the user-interface stops responding it is sometimes possible to grab some diagnostics to help debug the issue. Open a browser and navigate to

[http://127.0.0.1:45100/setinfo?name=AZMSG&value=AZMSG;0;config;log-diags;;](http://127.0.0.1:45100/setinfo?name=AZMSG&value=AZMSG;0;config;log-diags;;)

(make sure you include the double ;; at the end of that)

If this 'page' loads then check the debug_1.log / debug_2.log as oen of these should contain some stack traces that might pinpoint the issue - these are in the 'logs' directory of the BiglyBT config folder (%appdata%\BiglyBT on Windows)

# High CPU usage

Refer to [[Performance-Tweaks]] for information on diagosing CPU issues.