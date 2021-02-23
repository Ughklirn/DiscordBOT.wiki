# General

There must be 4 text documents in the JAR-file directory.

These 4 text files are:
* key.txt
* clans.txt
* games.txt
* tchannel_music.txt

# Description

## key.txt

The token of the bot is stored in key.txt. This is simply inserted into the first line. 

## clans.txt

Several clans can exist. One line is used per clan name in the text document. These must have the identical name as on the Discord server. As soon as a user joins a clan, it will be removed from the old clan beforehand, if it exists.

## games.txt

Several game groups can exist. One line is used per group name in the text document. These must have the identical name as on the Discord server. A user can belong to several game groups.

## tchannel_music.txt

In this text file, the channel IDs of the text channels that are to accept the music command are stored. One line is used per channel ID. Comments can be made with the hash -> #.