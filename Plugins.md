BiglyBT supports various plugins to extend its features. Some are actually built into BiglyBT and don't need installing. Others have separate repositories and documentation, see https://github.com/BiglySoftware/

For example, the 'Command Runner' plugin can be found at https://github.com/BiglySoftware/BiglyBT-plugin-azexec

External plugins can be installed by going to the Tools menu and selecting Plugins->Get Plugins

## Built In Plugins ##

### Simple API ###

This was added to initially support a the adding of a tag or category to a download but can easily be extended. The intent is that it would be called from a local script - the external plugin "BiglyBT Web Remote" has a very extensive API for interacting with BiglyBT but is more complicated to use, hence the addition of this plugin.

An 'apikey' is required for all operations as a security measure, this can be found in the plugin configuration under Plugins->Simple API. You can set this to whatever you want or use the suggested value.

Operations are performed via a simple URL and currently the response is via HTTP code - 200 indicates success.

Typically the plugin will accept connections to local host on the (default) port of 6906:

`http://127.0.0.1:6906/?apikey=<key>&...`

#### Add Tag
To add a tag to a download the remainder of the URL is

`method=addtag&hash=<download hash>&tag=<tag name>`

#### Remove Tag

To remove a tag from a download:

`method=removetag&hash=<download hash>&tag=<tag name>`

#### Set Category

To set a download's category: (Use "" for uncategorized):

`method=setcategory&hash=<download hash>&category=<category name>`

#### Set Networks

To set a download's networks (valid networks are "Public", "I2P" and "Tor"):

`method=setnetworks&hash=<download hash>&networks=<comma separated network list>`

#### Set Peer Sources

To set a download's peer sources (valid sources are "Tracker", "DHT", "PeerExchange", "Plugin", "Incoming" and "HolePunch"):

`method=setpeersources&hash=<download hash>&peersources=<comma separated peer sources list>`

You can prefix a peer source with "+" or "-" to add to/remove from the existing set. For example, to remove DHT and Peer Exchange you would use

`...&peersources=-DHT,-PeerExchange`

Note also that you must URLEncode "+" as "%2B" and you should also really encode "," as "%2C"


#### Set a Download's Attributes

For simple attributes this method can be used:

`method=setdownloadattribute&hash=<download hash>&name=<attribute_name>&value=<attribute_value>[&name=<...>&value=<...>]*`

Supported attributes:

* completedon: value=seconds since January 1st 1970
* displayname: download's display name
* savepath: download save path - rename the download name/folder only, can't be used to generally move the download location
* torrentname: name of the torrent
* usercomment: user comment
* ipfilterenable: whether or not the download's IP filter is enabled; value=true/false
* uploadspeedlimit: rate in bytes/sec, -1=disabled, 0=unlimited.
* downloadspeedlimit: rate in bytes/sec, -1=disabled, 0=unlimited.
* pluginoption: value=URL Encoded list of parameters: id=pluginid, enableannounce=true/false. Currently only defined for the "mldht" plugin. Example usage `...&name=pluginoption&value=id%3Dmldht%26enableannounce%3Dfalse`
   

#### List Downloads ####

You can list downloads with the result being returned as a JSON array:

`method=listdownloads`

#### List a Download's Files ####

You can list a download's files with the result being returned as a JSON array:

`method=listfiles&hash=<download hash>[&calc_root_hashes=<0|1>]`

The optional parameter "calc_root_hashes" can be supplied to force a V2 root file hash to be computed for V1 torrents.

#### Set a Download's File Attributes ####

You can set a download's file attributes:

`method=setdownloadfileattribute&hash=<download hash>&index=<index>&name=<attribute_name>&value=<attribute_value>[&index=<...>&name=<...>&value=<...>]*`

Supported attributes:

* datapath: value=absolute file path for the file's data
* skipped: whether the file is downloaded or not; value true/false
* priority: value=numeric file priority, positive or negative (note that in the UI "low"==-1, "normal"=0, "high"=1)

#### Rename a Download ####

You can rename a download's display name, save path and torrent name:

`method=renamedownload&hash=<download hash>&from=<from pattern>&to=<replacement>[&options=<options>]`

where:
* from pattern: a regular expression, see [Regular Expressions](Regular-Expressions)
* replacement: replacement text, can be empty to remove matches. Supports $1 etc for capture groups
* options: an optional string containing 'display', 'data', 'torrent' to select what is renamed

If no options are supplied then everything is renamed.

#### Add a Download ####

You can add a download from a torrent file, magnet URI or torrent download URL using

`method=adddownload&[file|magnet|url]=<absolute path|magnet URI|torrent download URL>`

Note that the file/magnet/url parameter names are synonymous, any of them can be used to add a file/magnet/url. Also the value needs to be URL-encoded.

#### List Download History 

`method=listdownloadhistory`

#### List Archived Downloads

`method=listarchiveddownloads`

#### Raise an Alert

To raise an alert against a download: (details is optional)

`method=alert&caption=<caption>&type=<info|error>&details=<extra information>`

#### Restart, Shutdown or Update BiglyBT (Since 3901_B09)

`method=restart|shutdown|update`

#### Invocation from Tags

Rather than continually extending the 'execute on assign' Tag function with more and more features it made sense to enhance the existing 'script' option to invoke SimpleAPI features directly. Given that this is an internal invocation the 'apikey' is not required. Also as it applies to a specific download the 'hash' is implicit. For example, to invoke the 'setnetworks' method to set the download's networks to 'I2P you would use the following script

`plugin( simpleapi, "method=setnetworks&networks=I2P" )`

or, to play a sound when a download is assigned to a Tag:

`plugin( simpleapi, "method=playsound[&file=<absolute path of .wav file>]" )`

Multiple commands can be executed by semi-colon separating them.

#### Mark Result Read In Subscription

`method=markresultsread&subscription_id=<subscription id>&subscription_result_id=<result_id>`
`method=markresultsread&subscription_id=<subscription id>&subscription_result_ids=<comma separated list of result_ids>`

#### Mark Result Read In All Subscriptions

This is identical to the above method but with the name set to 'markresultsreadinall'

#### Invocation from Subscriptions

Subscriptions have an "execute on new result" item allowing a script to be specified via a right-click menu item. In this case the 'subscription_id' and 'subscription_result_id(s)' are supplied automatically. To mark a new result as read you would use the following script

`plugin( simpleapi, "method=markresultsread" )`

#### Invocation from browser protocol handler

As an example, to add a magnet URI from a browser the following could be used (on Windows)

`C:\Windows\System32\curl.exe --get --data "apikey=<api-key>&method=adddownload" --data-urlencode "magnet=%1" "http://<ip>:6906" `

#### Examples ####

One of our users, Droo, has created an HTML page that uses the SimpleAPI to list your downloads and allow you to make various modifications to them:

Version 1: Initial release<br>
Version 1.1.1: Added support for disabling mlDHT announces<br>
Version 1.2: Added support for setting download upload/download speed limits<br>

[droo-simple-api-util_v1.2.html](https://raw.githubusercontent.com/wiki/BiglySoftware/BiglyBT/files/droo-simple-api-util_v1.2.html)

Save the file as a local HTML file and then open it in your browser. Enter your API key and experiment.