The swarm merging feature allows you to download the same file using multiple torrents.  This give you two important benefits:

1. This typically results in faster downloads.
1. When one torrent is incomplete and has no seeds, you can finish the file with the second torrent, and be the hero that provides the final pieces to the swarm with the incomplete torrent.  BiglyBT will also prioritize pieces that are missing from either swarm for faster healing.

# UI

1. Swarm Merge Column.  This displays the number of bytes you've merged from the other torrent.  The tooltip will list the files it is merging
1. You will receive notifications in the bottom right corner of BiglyBT when a file is successfully merged or when a merge has failed.
1. Configuration is visible in Advanced mode in Tools->Options->Files.  From there you can turn on or off Swarm Merging (default is on), as well as whether you want BiglyBT to complete all torrents with the same file, instead of just one (default is just one).  Enabling this lets you seed an incomplete torrent swarm from a completed torrent.

# Caveats

1. You will end up having multiple copies of the same file.
2. File matching is based only on size.  This could result in mismatches.  Swarm Merging will fail in this case and report the issue.

# Finding Torrents with the Same File

1. With Swarm Discoveries, you can open the context menu on a file you wish to find duplicates of, and choose "Swarm Discoveries: File Size"
1. Per torrent chat will display messages when other users in the swarm have found matching files.

