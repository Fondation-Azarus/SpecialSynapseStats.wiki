**Welcome to the SpecialSynapseStats wiki !**
It contains a lot of things that might interest youas a server owner.
This plug-in can also be included in your own ones if you want to use the stat system.

_I'm not natively English so don't be surprised if you find some errors or weird sentences._
_When talking about data I will use the word datum for singular and data for plural as it's seems to be the correct way of reffering to these things if I believe the information I've found online._

All Role IDs, Team IDs, Roletypes, etc... can be found [here](https://docs.synapsesl.xyz/resources).

***

## SSS Profile
The SSS Profile is a list of datum that each player (who hasn't enabled "Do Not Track" (DNT) or who gave their consent, these conditions don't apply if you enabled `securityStatsEnabled`) has, it contains, but is not limited to, all the datum listed beneath.

If you enabled `securityStatsEnabled` then every player who connects will receive a SSS Profile if they don't already have one.

It can be accessed by the `.SSSProfile` command by other players (except if the player enabled "Do Not Track" (DNT) and didn't give their consent) as well as the player itself.
The player can see all their data (by default) but other players (except moderators with the `vanilla.PlayerSensitiveDataAccess` permission) can't see their private data (which you can configure).
Every datum which isn't handled by this plug-in will also be included (so basically every datum is included).



***

## Registered data TO DO
Data are stored using Synapse's DataBase system, they are stored inside a `Dictionary`, the `Dictionary` class stores keys and their corresponding value. Both the key and the value are `string`s.

![Dictionary Synapse](https://user-images.githubusercontent.com/59416055/158857335-75fe71af-17d2-4f24-8c1f-7e95bd7554e1.png)

_You should use keys when referring to a stat for example when you're translating/configuring._

Data that SpecialSynapseStats handles :
| key | Description |
| :--------: | :------ |
| ConsentDNT | Stores wether the player (who enabled "Do Not Track" (DNT)) gave their consent or not. |
| First login | Stores the first connection day and hour if the player hasn't enabled "Do Not Track" (DNT) ; otherwise, stores the current day and hour when a player gives their consent. |
| Playtime | Stores the number of minutes the player played. |
| BigLevel | Stores the number of BigLevels. |
| Level | Stores the number of levels. |
| XP | Stores the amount of XP. |
| Started round | Stores the number of rounds which started when the player was connected. |
| Ended round | Stores the number of rounds which ended while the player was connected. |
| Complete round | Stores the number of "complete rounds" a player played, this number is calculated by taking the minimum between `Started round` and `Ended round`. |
| Escape | Stores the number of times the player escaped. |
| Kill | Stores the numbre of kills the player did, it doesn't include teamkills. ||
| Inflicted damage | Stores the amount of damage the player has afflicted. |
| Death | Stores the number of deaths the player got. |
| Received damage | Stores the amount of damage the player suffered. |
| Teamkill | Stores the number of teamkills. |
| Kick | Stores the number of times the player got kicked. |
| Ban | Stores the number of times the player got banned. |
| Total ban duration | Stores the amount of time (in minutes) the player got banned in total. |

Depending on your configs SpecialSynapseStats can also regiter specific item usage and how many times the player spawned as a specific class, these will be stored with the item/role name as a key.

***

## Commands TO DO
This plug-in brings 5 new commands :
| Command | Permission | Function |
| :-------------: | :--------: | :------ |
| .ConsentDNT |  | Allows the server to store data about the player even if the player enabled "DoNotTrack". |
| .RevokeConsentDNT |  | Revokes the player's consent to store data and deletes all their already existing data except if you enabled `securityStatsEnabled`, in that case it will reinitialize every dataum except those used for security purposes. |
| .SSSProfile [Someone's nickname or ID] ['staff' if you want to see someone else's private stats] |  | Shows a SSS profile. Only players with the `vanilla.PlayerSensitiveDataAccess` permission can use the "staff" argument. |
| .SetData [] [] [IDs] | SpecialSynapseStats.SetData | TO DO Tries to find the key first (also works with translations), if it doesn't exist it will create it. |
| .GiveXP [XP amount] [IDs] | SpecialSynapseStats.GiveXP | TO DO |

***

## Configs
| Config name | Type | Description |
| :------------: | :------: | :------ |
| disabled | bool | Is the plug-in disabled ? If it is, other plug-ins will still be able to add data/XP. |
| utc | int | What UTC timezone should be used for login hours, for example if you live in France `utc` should be equal to `1`. |
| xpMultiplier | float | All XP will be multiplied by this value, if you want to make a "Double XP event" `xpMultiplier` should be equal to `2`, if you want to disable XP entirely `xpMultiplier` should be equal to `0`. **Don't use a negative value.** |
| firstLevelXpNeeded | float | How much XP is needed to pass first level. |
| xpRorQ | bool | Should the plug-in use `qXpLevel` rather than `rXpLevel` ? It will change how much XP needed to pass another level, if you use `qXpLevel` then in order to pass the next level the player will need the amount of XP he needed to get to his current level multiplied by `qXpLevel`, if you use `rXpLevel` then instead of multiplying the amount of XP it will rather be added. |
| rXpLevel | float | Adds to the current level's XP needed to get tge next one's. |
| qXpLevel | float | Multiplies to the current level's XP needed to get tge next one's. |
| nmbrLevelNeededBigLevel | int | How many levels are necessary to get one big level, "big levels" can be compared to "prestige" in COD games. |
| listXpRewardsRoleID | List<XpRewardsRoleID> | A list of `XpRewardsRoleID`, depending on the action, plug-ins will access this list to find one `XpRewardsRoleID` corresponding to the player's Role ID/team. |
| xpGeneralPerMinute | float | How much XP should be rewarded to every connected player per minute after the reound started. |
| guardMTF | bool | Should Facility Guards be considered as a part of the MTF team ? If not then this plug-in and other ones using it will not give XP rewards to Facility guards like they are MTF. |
| scpEscape | bool | Should SCP be able to escape ? (Only work with default SCP) |
| assistEscapeSurfaceZone | bool | Must the escaped person's allies be at the surface to receive assist escape XP ? |
| scp106GrabXp | float | XP given to SCP-106 when he grabs someone (not necessarily a kill).
| warheadScpKillAssist | bool | Should SCP killed by Alpha Warhead other than instances count as a kill assist on SCP for SCP Foundation staff ? If true, then every SCP killed by the Alpha Warhead will reward with XP every SCP Foundation staff just like an assisted kill on SCP would. |
| spawnClassRegister | bool | Should player spawning in a specific class be registered ? |
| itemUseRegister | bool | Should item usage be registered ? |
| privateStats | List<string> | A list of stats that should be private (don't use the translation, instead use the key). |
| securityStatsEnabled | bool | Should this plug-in create a SSS Profile for security purposes ? If yes, then every player who connects will get a SSS Profile. This SSS Profile might not behave the same way though so setting this to `true` isn't recommended but if you do there shouldn't be any errors. |
| securityStats | List<string> | A list of stats that can be used for security purposes, they can be changed in order to store values even if the player enabled "Do Not Track" (DNT) and didn't give their consent. It will only be used if you enabled `securityStatsEnabled`. YOU SHOULDN'T PUT IN THIS LIST STATS WHICH AREN'T USED TO ENSURE SECURITY AS IT'S FORBIDDEN (PLAYERS CAN EASILY VERIFY WHETHER YOU'RE ABUSING OF THIS CONFIG OR NOT). |
| securityStatsInverted | bool | Should securityStats be inverted ? If they are then stats which aren't contained in `securityStats` will be considered as stats that ensure security. It can be useful if you have a lot of stats for security purposes but in that case you'll have to add non security stats in `securityStats`. |
| xpConsoleColor | string | In what color should XP console messages be sent ? |
| levelConsoleColor | string | In what color should level console messages be sent ? |
| bigLevelConsoleColor | string | In what color should big level console messages be sent ? |
| secretStats | List<string> | A list of stats that should be hidden when using the `.SSSProfile` command, stats cannot be hidden if they are included in `securityStats` while `securityStatsEnabled` is equal to `true`. |
| secretStatString | string | Stats that contain this `string` will automatically be considered as secret when using the `.SSSProfile` command. |


`XpRewardsRoleID` :
| Attribute | Type | Translation | Description
| :------------: | :-----: | :--------: | :------ |
| roleID | int |  | When a player does specific actions, this plug-in will try to find a `XpRewardsRoleID` with his Role ID. |
| teamID | int |  | When a player does specific actions, this plug-in will try to find a `XpRewardsRoleID` with his Team ID if one with his Role ID doesn't exist. |
| roleType | RoleType |  | When a player does specific actions, this plug-in will try to find a `XpRewardsRoleID` with his Role Type if one with his Role/Team ID doesn't exist. |
| survivalXp | float |  | The amount of XP rewarded each minute while alive. |
| escapeXp | float | escapeMessage | The amount of XP rewarded for escaping. |
| escapeAssistXp | float | escapeAssistMessage | The amount of XP rewarded to the player's allies when the player escapes, they may need to be in surface zone depending on `assistEscapeSurfaceZone`. |
| captureXp | float | captureMessage | The amout of XP rewarded for capturing an ennemy and extracting them. |
| roleIDKillXp | IDictionary<int, float> | killMessage | A list containing the amout of XP rewarded for killing a victim with a specific Role ID. |
| teamIDKillXp | IDictionary<int, float> | killMessage | A list containing the amout of XP rewarded for killing a victim with a specific Team ID, only works if victim's Role ID wasn't included in `roleIDKillXp`. |
| roleKillXp | IDictionary<RoleType, float> | killMessage | A list containing the amout of XP rewarded for killing a victim with a specific Role Type, only works if victim's Role/Team ID wasn't included in `roleIDKillXp`, nor in `teamIDKillXp`. |
| teamKillXp | IDictionary<Team, float> | killMessage | A list containing the amout of XP rewarded for killing a victim part of a specific Team, only works if victim's Role/Team ID and RoleType wasn't included in `roleIDKillXp`, `teamIDKillXp`, nor `teamKillXp`. |
| scpKillAssistXp | float | scpKillAssistMessage | The amount of XP rewarded when one of the player's allies kill a SCP. Depending on `warheadScpKillAssist` the player might get the XP reward if they're part of the SCP foundation staff when the SCP is killed by the Alpha Warhead. |
| scpEscapeXp | float | scpEscapeMessage | The amount of XP rewarded when a SCP escapes. |
| warheadXp | float | warheadMessage | The amount of XP rewarded when the Alpha Warhead explodes. |

*Note : `roleType`/`roleKillXp` and `teamKillXp` are respectively based on Role Types and Teams, which can really mess with Custom Roles, therefore you shouldn't use them if you don't know what you're doing, but to make it simple : The Role Type is like the appearance (for example : a Custom Role could have the appearance (= Role Type) of a Class-D while having a completely different Role/Team ID).*

Default configs : (You shouldn't use them without any changes or expect **very** imbalanced XP rewards) TO DO
```
[SpecialSynapseStats]
{
# Before modifying configs, you should read the GitHub wiki, if you have any questions you can always contact me on Discord ! Plug-in disabled ? :
disabled: false
# What's your UTC ? :
utc: 1
# XP multiplier :
xpMultiplier: 1
# XP needed for first level :
firstLevelXpNeeded: 200
# Should this plug-in use 'qXpLevel' (if false it will use 'rXpLevel')
xpRorQ: false
# Adds to the current level's XP needed to get the next one's :
rXpLevel: 30
# Multiplies the current level's XP needed to get the next one's :
qXpLevel: 1.04999995
# How many levels are necessary to get one big level :
nmbrLevelNeededBigLevel: 35
# The amount of XP a specific role or team should get for a specific action :
listXpRewardsRoleID:
- roleID: 1
  teamID: -1
  roleType: None
  survivalXp: 5
  escapeXp: 100
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp:
    6: 20
    15: 35
  teamIDKillXp:
    1: 40
    0: 80
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 6
  teamID: -1
  roleType: None
  survivalXp: 6
  escapeXp: 100
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp:
    1: 10
  teamIDKillXp:
    2: 40
    0: 100
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 50
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 15
  teamID: -1
  roleType: None
  survivalXp: 7
  escapeXp: 0
  escapeAssistXp: 50
  captureXp: 50
  roleIDKillXp:
    1: 8
  teamIDKillXp:
    2: 35
    0: 100
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 50
  scpEscapeXp: 0
  warheadXp: 0
- roleID: -1
  teamID: 1
  roleType: None
  survivalXp: 7
  escapeXp: 0
  escapeAssistXp: 60
  captureXp: 35
  roleIDKillXp:
    1: 10
  teamIDKillXp:
    2: 30
    0: 100
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 50
  scpEscapeXp: 0
  warheadXp: 0
- roleID: -1
  teamID: 2
  roleType: None
  survivalXp: 7
  escapeXp: 0
  escapeAssistXp: 20
  captureXp: 42
  roleIDKillXp:
    6: 5
    15: 20
  teamIDKillXp:
    1: 30
    0: 10
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 0
  teamID: -1
  roleType: None
  survivalXp: 2.5
  escapeXp: 30
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp:
    1: 5
    6: 5
    15: 5
  teamIDKillXp:
    2: 3
    1: 5
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 9
  teamID: -1
  roleType: None
  survivalXp: 2.5
  escapeXp: 30
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp:
    1: 5
    6: 5
    15: 5
  teamIDKillXp:
    2: 3
    1: 5
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 5
  teamID: -1
  roleType: None
  survivalXp: 5
  escapeXp: 50
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp:
    1: 4
    6: 4
    15: 4
  teamIDKillXp:
    2: 3
    1: 4
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 3
  teamID: -1
  roleType: None
  survivalXp: 2
  escapeXp: 10
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp: 
  teamIDKillXp: 
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 7
  teamID: -1
  roleType: None
  survivalXp: 2
  escapeXp: 0
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp: 
  teamIDKillXp: 
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 17
  teamID: -1
  roleType: None
  survivalXp: 2.5
  escapeXp: 50
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp:
    1: 5
    6: 5
    15: 5
  teamIDKillXp:
    2: 4
    1: 5
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
- roleID: 16
  teamID: -1
  roleType: None
  survivalXp: 2.5
  escapeXp: 50
  escapeAssistXp: 0
  captureXp: 0
  roleIDKillXp:
    1: 5
    6: 5
    15: 5
  teamIDKillXp:
    2: 4
    1: 5
  roleKillXp: 
  teamKillXp: 
  scpKillAssistXp: 0
  scpEscapeXp: 0
  warheadXp: 0
# XP given to connected players in general :
xpGeneralPerMinute: 7.5
# Should Facility Guards be considered as a part of the MTF team ? :
guardMTF: false
# Can a SCP escape ? :
scpEscape: true
# Must the escaped person's allies be at the surface to receive assist escape XP ? :
assistEscapeSurfaceZone: false
# XP given to SCP-106 when he grabs someone :
scp106GrabXp: 6
# Should SCP killed by Alpha Warhead other than instances count as a kill assist on SCP for SCP Foundation staff ? :
warheadScpKillAssist: true
# Should player spawning in a specific class be registered ? :
spawnClassRegister: false
# Should item usage be registered ? :
itemUseRegister: false
# A list of stats that should be private :
privateStats:
- ConsentDNT
- Teamkill
- Kick
- Ban
- Total ban duration
# Should this plug-in create a SSS Profile for security purposes ? :
securityStatsEnabled: false
# A list of stats that can be used for security purposes :
securityStats:
- Kick
- Ban
- Total ban duration
# Should securityStats be inverted ? :
securityStatsInverted: false
# In what color should XP console messages be sent ? :
xpConsoleColor: grey
# In what color should level console messages be sent ? :
levelConsoleColor: grey
# In what color should big level console messages be sent ? :
bigLevelConsoleColor: grey
# A list of stats that should be hidden when using the `.SSSProfile` command, stats cannot be hidden if they are used for security purposes :
secretStats: ::lcb::::rcb::
# A string that automatically turns stats which contain this string into a secret stat :
secretStatString: SecretStat
}
```

***

## Translations

You can hide the hint message from a player when he receives XP by writing "none".
As you may have noticed, at the end of translations there is a `Dictionnary` (`translationDictionnary`), this `Dictionnary` is used to translate a key before it's shown to a player via the `.SSSProfile` command, with this list you can translate any datum including data which aren't handled by this plug-in.


Default translations : TO DO
```
[ENGLISH]
{
cantAddDataHint: Welcome, we detected that you enabled 'Do Not Track' which means that we can't store any data from you, please go in your console for more info.
cantAddDataConsoleMessage: We detected that you enabled 'Do Not Track' which means that we can't store any data from you like the amount of rounds you played or kills you got, it also means you won't be able to use the XP system, however you can give your consent by writing `.ConsentDNT` in this console.
xpMessage: +%xp%XP
levelMessage: Level %level%
bigLevelMessage: Congratulations ! You're prestige %bigLevel% !
killMessage: Killed %victim%
escapeMessage: Escaped
escapeAssistMessage: '%player% escaped'
captureMessage: '%player% captured'
scpKillAssistMessage: Assisted kill on SCP
scpEscapeMessage: SCP escaped
warheadMessage: Warhead exploded
scp106grabMessage: none
consentOkMessage: Your consent was received, you should be able to access new features !
alreadyGivenConsentErrorMessage: You already gave your consent.
dNTNotEnabledErrorMessage: You didn't enable the `Do Not Track` parameter. REVOKING YOUR CONSENT WILL IMMEDIATELY DELETE ALL YOUR DATA, WE CAN'T RESTORE THEM AFTERWARDS SO BE SURE YOU REALLY WANT T0 DO THIS BEFORE ENTERING THIS COMMAND.
revokeDNTAddConfirmationErrorMessage: Add 'Confirmation' to this command before entering it if you're sure you want to revoke your consent. REVOKING YOUR CONSENT WILL IMMEDIATELY DELETE ALL YOUR DATA, WE CAN'T RESTORE THEM AFTERWARDS SO BE SURE YOU REALLY WANT T0 DO THIS BEFORE ENTERING THIS COMMAND.
revokeDNTOkMessage: Data successfully deleted.
noPlayerWithIDErrorMessage: No player with this ID was found.
noPlayerWithNicknameErrorMessage: No player with this nickname was found.
noPermissionErrorMessage: You need the 'vanilla.PlayerSensitiveDataAccess' to access private stats.
seeProfilErrorMessage: This player's SSS Profile isn't accessible.
seeProfilOkMessage: You should see a SSS Profile.
translationDictionnary:
  First login: First login
  Playtime: Playtime
  Prestige: Prestige
  Level: Level
  XP: XP
  Started round: Started round(s)
  Ended round: Ended round(s)
  Complete round: Complete round(s)
  Escape: Escape(s)
  Kill: Kill(s)
  Inflicted damage: Inflicted damage(s)
  Death: Death(s)
  Received damage: Received damage(s)
  Teamkill: Teamkill(s)
  Kick: Kick(s)
  Ban: Ban(s)
  Total ban duration: Total ban duration
}
```

***

## You want to use this system ?
This plug-in contains a lot of static method you can easily use in your own plug-ins (like `AddDataFloat` or `AddExp`). 
Every static method has a summary explaining what it does.
All you need to do is to add a reference to the `.dll` file in your plug-in (on Visual Studio you can simply right-click on "References" > "Add").
(If your plug-in uses SpecialSynapseStats then you should always have both `.dll` files in your plugin directory.)

Every static method is accessible through the public `SSSMethods` class.