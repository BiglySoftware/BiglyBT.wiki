# BiglyBT hangs or is slow to respond/react

If the user-interface stops responding it is sometimes possible to grab some diagnostics to help debug the issue. Open a browser and navigate to

[http://127.0.0.1:45100/setinfo?name=AZMSG&value=AZMSG;0;config;log-diags;;](http://127.0.0.1:45100/setinfo?name=AZMSG&value=AZMSG;0;config;log-diags;;)

(make sure you include the double ;; at the end of that)

If this 'page' loads (if it doesn't load you will get an error such as 'connection refused', if it does load then you will see some kind of result such as a black page) then check the debug_1.log / debug_2.log as one of these should contain some stack traces that might pinpoint the issue - these are in the 'logs' directory of the BiglyBT config folder (%appdata%\BiglyBT on Windows). Since 2401 the thread state is also dumped into a log file named 'ThreadDump.log'.

# High CPU usage

Refer to [[Performance-Tweaks]] for information on diagosing CPU issues.

# Reporting Problems

Issues can be reported by going to https://github.com/BiglySoftware/BiglyBT/issues - please search for existing information about your problem before raising a new issue.

To help diagnose issues you can attach a 'debug.zip' file to your report, go to the Help menu in BiglyBT and select the menu option to generate debug information.
