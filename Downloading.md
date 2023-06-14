## Why are my download slow?

This is a common question and there is no simple answer as many things can influence your upload and download rates.

### Insufficient seeds

The first thing to do is evaluate the health of the swarm. A healthy swarm will have a number of seeds that have the complete download and are available to send you data. Depending on your download it will probably have one or more trackers, these can be seed in the "sources" sub-tab for the download. It may also use decentralised trackers (the built in BiglyBT tracker, the "mainline DHT" tracker if you have this installed and the I2P tracker if the download uses this network). Check the "seeds" column to see how many seeds each source is reporting. Note that the values reported aren't guaranteed to be accurate but it is a good starting point.

If the swarm has zero or a low number of seeds then there are few potential sources of the data you want to download.

You can see the actual seeds you are connected to by checking the "peers" sub-tab.

If the peers sub-tab shows attempted to connections (indicated by a state of "connecting") that disappear after a while then this generally means that the peers are no longer available - this is quite common.

### Poor seed-to-peer ratio

Even when there are seeds available, if there are a large number of peers (also known as "leechers") attempting to download then your download may be slow. This is because the seeds' upload bandwidth is spread across all the downloading peers. If there are 10 seeds and 100 peers then each seed's upload is shared across 10 peers.

Often when a popular download becomes available for the first time this will be the case.


### Saving to a slow device

### You have a speed limit set

### Fake/poisoned swarm

### Saturated upload

Although this generally doesn't occur with a consistently slow download it can impact your overall download speed. Your upload is saturated when you are uploading at, or close to, your maximum upload bandwidth. When this happens it can interfer with your downloading as the necessary control messages to the remote peer are delayed. In general it is recommended that you cap your maximum upload speed to 80% of the maximum.