## MySQL_host:
**The IP address of the database**

## MySQL_Port
**The port for the DB address**

## MySQL_Database
**The name of the database where the tutorials data is to be stored**

## MySQL_username
**The username for access to the DB**

## MySQL_password
**The associated password of the username used to access the DB**

## Learning_Menu_Slot
**The slot that the learning menu should appear in**

## Compulsory_Tutorial
**Whether or not the player must complete a compulsory tutorial before doing other tutorials**

true or false

If you have selected this as true then you must specify a promotion type (below)

If you have selected this as false then the options below can be blank or anything. They will be ignored.

## Compulsory_Tutorial_Promotion_Type
**Specifies the type of promotion that occurs on completion of the compulsory tutorial**

Can be one of 4 options:
1. 'none' - No promotion occurs
2. 'track' - User is promoted along an LP track
3. 'manualpromote' - User is stripped of one rank and given another
4. 'rank' - User is given a rank (Added to an LP group)

## Compulsory_Tutorial_Promotion_RankOld
**Used if 'track' or 'manualpromote' are selected**

Specifies the rank to remove from the player in a manual promote or a track promotion.
In a track promotion it is less applicable, and if in doubt can be set to the rank below that of the new rank

## Compulsory_Tutorial_Promotion_RankNew
**Used if 'track' or 'manualpromote' are selected**

Specifies the rank to give to a player in a manual promote or a track promotion.
In a track promotion, the tutorials plugin will promote a player through the track up to this rank. If a player is already of this rank or higher, then it won't promote them further.

## Compulsory_Tutorial_Promotion_Track
**Used if 'track' is selected**

Specifies the name of the track to promote a player through

## Compulsory_Tutorial_Promotion_TrackOutline
**Used if 'track' is selected**

Outlines the order of ranks in the track.
It is very important that this is kept up to date as it gives the plugin vital information about the nature of ranks in the track.

## Lobby_TP_Type
**Specifies what type of TP is to occur on lesson/newlocation completion**

1. 'UKLobby' - Used by the BTE UK team and transfers the player to a different, lobby, server
2. 'LobbyLocation' - Used when you want to specify a location and world on the tutorials server

## UK_Global_DB
**Used if selecting UKLobby above**

- Specifies the DB to connect to

## UK_Global_Username
**Used if selecting UKLobby above**

- Specifies the username of the DB

## UK_Global_Password
**Used if selecting UKLobby above**

- Specifies the password of the DB

## Lobby_World
**Used if selecting LobbyLocation above**

- The world of the lobby

## Lobby_X
**Used if selecting LobbyLocation above**

x coordinate of lobby spawn

## Lobby_Y
**Used if selecting LobbyLocation above**

y coordinate of lobby spawn

## Lobby_Z
**Used if selecting LobbyLocation above**

z coordinate of lobby spawn

## Lobby_Pitch
**Used if selecting LobbyLocation above**

Yaw of lobby spawn

## Lobby_Yaw
**Used if selecting LobbyLocation above**

Pitch of lobby spawn