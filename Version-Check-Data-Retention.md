BiglyBT contacts a version server periodically to check its update status - the components checked are

* Core version
* Beta version (when the user has joined the beta program)
* UI Library (SWT) version

To do so various details of the user's installation are sent to the server.

Currently none of this data is retained beyond the duration of the call - it is purely used to decide how to inform the user if updates are available.
