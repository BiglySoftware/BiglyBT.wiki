Friends, unlike [Decentralized Chat](Decentralized-Chat), allow you to establish **persistent** relationships with other BiglyBT users.

Each BiglyBT install has a unique public and private key pair that is used to both identify the client and also encrypt communication between that client and another - in the future this may be extended to support alternate identities for communicating annonymously, but until then remember that your public key is linked to your public identity on the internet.

Set yourself a Friends nickname be going to the options under Tools->Options->Plugins->Friends

### Boosting
When you and a friend are connected to the same download you can boost each other's download speeds. When this is occurring you will see an indication in the status bar:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/BiglySoftware/BiglyBT/images/friends_boosting.png">
</p>

### Sharing Torrents

You can send a torrent for an existing download to a connected friend via the context menu in the library:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/BiglySoftware/BiglyBT/images/friends_sendtorrent.png">
</p>

### Sharing Feeds

If you have more things to share with friends then a convenient way to do this is to set up a Tag. Assign the things you want to share to that Tag and share that Tag with either all your friends or selected ones by right-clicking on the Tag in the sidebar:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/BiglySoftware/BiglyBT/images/friends_sharetag.png">
</p>

Your friends will then see the tag as being shared with them in their Friends view - they can right click to subscribe.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/BiglySoftware/BiglyBT/images/friends_subscribetag.png">
</p>

This creates a Subscription for them - they can then set this up as desired (e.g. enable auto-download to automatically download everything assigned to that Tag). Of course the Friend Boost will kick in to prioritize the download.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/BiglySoftware/BiglyBT/images/friends_subscription.png">
</p>

### Backup

As your identity is important to preserve (other friends will have this in their configuration) you should regularly backup your BiglyBT data (See Tools->Options->Backup & Restore). You can also separately export your public/private keys under Tools->Options->Security.

If you lose your keys, and you have no backup, then you will need to go through the annoying process of re-establishing relationships with all of your friends.

### Public Profile

Your public profile contains a list of properties that you want to be made generally available. They can be seen, for example, in decentralized chat, when the option is enabled to post your friend key to public chats.

Each line should consist of a single 'name=value' pair. Some pre-defined properties are

* email - primary email address
* www - your web site
* facebook - facebook link  (e.g. https://www.facebook.com/BiglyBT)
* twitter - twitter link (e.g. https://twitter.com/BiglyBT)
* instagram - instagram link 
* country - 2 character country code, e.g. US (since 2203_B14)

Values can contain anything, however http(s) urls, BiglyBT chat, subscription and magnet URIs will be treated specially when displayed.

Since 2203_B14 the 'country' property will cause that country's flag to be displayed against your nickname in decentralized chat.

Occurrences of '${ip}' in values will be replaced by your public/external IP address.

Here is an example profile:
```
email=test@example.com
www=https://www.example.com/stuff
icecast=http://${ip}:8000/MyMusic
cat chat=chat:?My%20Cat%20Chat
```

You are free to add arbitrary entries as well. Entries can also be repeated if required.

### Anonymous Friends

Since 1801_B35 there is support for a separate friend identity for use when the I2P Helper plugin is installed. You can specify a separate nick, online status and profile in the configuration. There is also integration with decentralized anonymous chats to parallel that for the public friend identity.