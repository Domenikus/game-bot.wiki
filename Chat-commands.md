# Bot chat commands

Chat command prefix depends on environment variable, default is '!'

## User commands:

**Available games:** apex, lol, tft

**Available platforms:** origin, xbl, psn

### Help:

Shows help

`!help`

### Register:

Register user for specific game. User can be registered to each available game once

`!register|{game}|{...}`


**Apex Legends:**

`!register|apex|{playerName}|{plattform}`

Example:
`!register|apex|Skittlecakes|origin`


**League of Legends**

`!register|lol|{playerName}|`

Example:
`!register|lol|Faker`


**Teamfight Tactics**

`!register|tft|{playerName}|`

Example:
`!register|tft|Faker`


***


### Unregister:

Unregister from game

`!unregister|{?game}`

Example: 

**League of Legends**
`!unregister|lol`

**All games**
`!unregister`


***


### Update:

Manual update all games the user is registered. Automatic updated depends on the value set in env variable

`!update`


***


### Show & Hide:

Show or hide certain types from games. Help command provides a better documentation.

`!show|lol|rank_solo`
`!hide|lol|rank_group`



