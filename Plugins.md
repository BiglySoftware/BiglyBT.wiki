BiglyBT supports various plugins to extend its features. Some are actually built into BiglyBT and don't need installing. Others have separate repositories and documentation, see https://github.com/BiglySoftware/

For example, the 'Command Runner' plugin can be found at https://github.com/BiglySoftware/BiglyBT-plugin-azexec

External plugins can be installed by going to the Tools menu and selecting Plugins->Get Plugins

## Built In Plugins ##

### Simple API ###

This was added in 2801_B20 to initially support a the adding of a tag or category to a download but can easily be extended. The intent is that it would be called from a local script - the external plugin "BiglyBT Web Remote" has a very extensive API for interacting with BiglyBT but is more complicated to use, hence the addition of this plugin.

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

To set a download's networks (valid networks are "Public", "I2P" and "Tor"): (Since 2801_B25)

`method=setnetworks&hash=<download hash>&networks=<comma separated network list>`