# IPv6
## Multiple Global Addresses
Some OS (Windows for example) have an option to create multiple global IPv6 addresses to support a level of privacy for the user. These can be seen as 'temporary' addresses when you invoke the `ipconfig /all` command. Unfortunately this can cause issues with BiglyBT IPv6 routing when there is an IPv6 firewall in place - you may well have configured it to accept incoming connections to BiglyBT but if the OS decides to route the BiglyBT traffic through an alternative temporary IPv6 address then this routing will not work.

BiglyBT will attempt to detect this situation from version 2101_B18 onwards and raise an alert. To resolve the issue you can either explicitly bind BiglyBT to the IPv6 address that you want it to use or alternatively disable the temporary IPv6 address generation within the OS itself.

You can disable the detection of this in BiglyBT via the 'Advanced Network Settings' options.

# Port Forwarding

https://en.wikipedia.org/wiki/Port_forwarding

One of the most common issues reported with peer-to-peer software, not just BiglyBT, is to do with incoming connections (i.e. when a peer attempts to connect to your computer to upload/download data). 

Various terms are used when incoming connections don't work, common ones being "I'm firewalled", "I have a NAT problem", "I can't open my port".

There are many possible reasons for things not working. Your ISP might not allow it. Your router might not be configured to allow it. Your computer's firewall/antivirus software might be blocking it. If you are using a VPN then it might not support incoming connections or might require configuration to do so...

For two peers to communicate at least one of them needs to be able to receive an incoming connection (ignoring hole punching covered below) - even if a peer can't connect to you, you will still be able to connect to it. Given that peer connections are bi-directional (they allow both upload and download). then generally speaking things still work, you just end up making outgoing connections to other peers. It is possible your downloads will be slower and you may not seed as effectively, but things will work.

## UPnP

https://en.wikipedia.org/wiki/Universal_Plug_and_Play

## Manual Forwarding

Connect to your router and configure it - you will need manufacturer specific instructions on how to do this.

## Carrier-grade NAT (CGNAT)

https://en.wikipedia.org/wiki/Carrier-grade_NAT

## Hole Punching

https://en.wikipedia.org/wiki/Hole_punching_(networking)

