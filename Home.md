**Welcome to the SpecialSynapseStats wiki !**
It contains a lot of things that might interest youas a server owner.
This plug-in can also be included in your own ones if you want to use the stat system.

***

## SSS Profile
The SSS Profile is a list of datas that each connected player has, it contains, but is not limited to, all the datas listed above.
It can be accessed by the `.SSSProfile` command by other player as well as the player itself.
The player can see all his datas but other players (except moderators with the `vanilla.PlayerSensitiveDataAccess` permission) can't see his private datas (which you can configure).

***

## Commands
This plug-in brings 3 new commands :
| Command | Function |
| :-------------: | :------ |
| .ConsentDNT | Allows the server to store datas about the player even if the player enabled "DoNotTrack" |
| .RevokeConsentDNT | Revokes the player's consent to store data and deletes all his already existing datas. |
| .SSSProfile {Someone's nickname or ID} {'staff' if you want to see someone else's private stats} | Shows a SSS profile. Only players with the `vanilla.PlayerSensitiveDataAccess` permission can use the "staff" argument. |

***

## Configs
| Config name | Type | Description |
| :------------: | :------: | :------ |
| disabled | bool | Is the plug-in disabled ? If it is, other plug-ins will still be able to add datas/XP. |
| utc | int | What UTC timezone should be used for login hours, for example if you live in France `utc` should be equal to `1`. |
| xpMultiplier | float | All XP will be multiplied by this value, if you want to make a "Double XP event" `xpMultiplier` should be equal to `2`, if you want to disable XP entirely `xpMultiplier` should be equal to `0`. **Don't use a negative value.** |
| firstLevelXpNeeded | float | How much XP is needed to pass first level. |
| xpRorQ | bool | Should the plug-in use `qXpLevel` rather than `rXpLevel` ? It will change how much XP needed to pass another level, if you use `qXpLevel` then in order to pass the next level the player will need the amount of XP he needed to get to his current level multiplied by `qXpLevel`, if you use `rXpLevel` then instead of multiplying the amount of XP it will rather be added. |
| rXpLevel | float | Adds to the current level's XP needed to get tge next one's. |
| qXpLevel | float | Multiplies to the current level's XP needed to get tge next one's. |
| nmbrLevelNeededBigLevel | int | How many levels are necessary to get one big level, "big levels" can be compared to "prestige" in COD games. |
| listXpRewardsRoleID | List<XpRewardsRoleID> | A list of `XpRewardsRoleID`, depending on the action, plug-ins will access this list to find one `XpRewardsRoleID` corresponding to the player's role ID/team. |
| xpGeneralPerMinute | float | How much XP should be rewarded to every connected player per minute after the reound started. |
| guardMTF | bool | Should Facility Guards be considered as a part of the MTF team ? If not then this plug-in and other ones using it will not give 
XP rewards to Facility guards like they are MTF. |
| scpEscape | bool | Should SCP be able to escape ? (Only work with default SCP) |
| assistEscapeSurfaceZone | bool | Must the escaped person's allies be at the surface to receive assist escape XP ? |
| scp106GrabXp | float | XP given to SCP-106 when he grabs someone (not necessarily a kill).
| warheadScpKillAssist | bool | Should SCP killed by Alpha Warhead other than instances count as a kill assist on SCP for SCP Foundation staff ? If true, then every SCP killed by the Alpha Warhead will reward with XP every SCP Foundation staff just like an assisted kill on SCP would. |
| privateStats | List<string> | A list of stats that should be private (don't use translation but rather the key). |

Default configs : (You shouldn't use them without any changes or expect **very** imbalanced XP rewards)
```[SpecialSynapseStats]
{
# Before modifying configs, you should read the GitHub wiki, if you have any questions you can always contact me on Discord ! Plug-in disabled ? :
disabled: false
# What's your UTC ? :
utc: 1
# XP multiplicator :
expMultiplier: 1
# XP needed for first level :
firstLevelExpNeeded: 200
# Should this plug-in use 'qXpLevel' (if false it will use 'rXpLevel')
xpRorQ: false
# Adds to the current level's XP needed to get the next one's :
rExpLevel: 30
# Multiplies the current level's XP needed to get the next one's :
qExpLevel: 1.04999995
# How many levels are necessary to get one big level :
nmbrLevelNeededBigLevel: 35
# The amount of XP a specific role or team should get for a specific action :
listExpRewardsRoleID:
- roleID: 1
  team: SCP
  survivalExp: 5
  escapeExp: 100
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
    6: 20
    15: 35
  teamKillExp:
    MTF: 40
    SCP: 80
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 6
  team: SCP
  survivalExp: 6
  escapeExp: 100
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
    1: 10
  teamKillExp:
    CHI: 40
    SCP: 100
  scpKillAssistExp: 50
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 15
  team: SCP
  survivalExp: 7
  escapeExp: 0
  escapeAssistExp: 50
  captureExp: 50
  roleIDKillExp:
    1: 8
  teamKillExp:
    CHI: 35
    SCP: 100
  scpKillAssistExp: 50
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 0
  team: MTF
  survivalExp: 7
  escapeExp: 0
  escapeAssistExp: 60
  captureExp: 35
  roleIDKillExp:
    1: 10
  teamKillExp:
    CHI: 30
    SCP: 100
  scpKillAssistExp: 50
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 0
  team: CHI
  survivalExp: 7
  escapeExp: 0
  escapeAssistExp: 20
  captureExp: 42
  roleIDKillExp:
    6: 5
    15: 20
  teamKillExp:
    MTF: 30
    SCP: 10
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 0
  team: SCP
  survivalExp: 2.5
  escapeExp: 30
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
    1: 5
    6: 5
    15: 5
  teamKillExp:
    CHI: 3
    MTF: 5
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 9
  team: SCP
  survivalExp: 2.5
  escapeExp: 30
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
    1: 5
    6: 5
    15: 5
  teamKillExp:
    CHI: 3
    MTF: 5
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 5
  team: SCP
  survivalExp: 5
  escapeExp: 50
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
    1: 4
    6: 4
    15: 4
  teamKillExp:
    CHI: 3
    MTF: 4
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 3
  team: SCP
  survivalExp: 2
  escapeExp: 10
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
  teamKillExp:
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 7
  team: SCP
  survivalExp: 2
  escapeExp: 0
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
  teamKillExp:
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 17
  team: SCP
  survivalExp: 2.5
  escapeExp: 50
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
    1: 5
    6: 5
    15: 5
  teamKillExp:
    CHI: 4
    MTF: 5
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
- roleID: 16
  team: SCP
  survivalExp: 2.5
  escapeExp: 50
  escapeAssistExp: 0
  captureExp: 0
  roleIDKillExp:
    1: 5
    6: 5
    15: 5
  teamKillExp:
    CHI: 4
    MTF: 5
  scpKillAssistExp: 0
  scpEscapeExp: 0
  warheadExp: 0
# XP given to connected players in general :
expGeneralPerMinute: 7.5
# Should Facility Guards be considered as a part of the MTF team ? :
guardMTF: false
# Can a SCP escape ? :
scpEscape: true
# Must the escaped person's allies be at the surface to receive assist escape XP ? :
assistEscapeSurfaceZone: false
# XP given to SCP-106 when he grabs someone :
scp106GrabExp: 6
# Should killing SCP other than instances count as a kill assist on SCP for SCP Foundation staff ? :
warheadScpKillAssist: true
# A list of stats that should be private :
privateStats:
- ConsentDNT
- Teamkill(s)
- Kick(s)
- Ban
- Total ban duration
}
```