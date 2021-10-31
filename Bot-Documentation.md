# Bot Commands Utilities

## [Kick User]
* Command: !kick
* Syntax: !kick {tagUser} {reason}
* Tip: Reason is a required field

## [Ban User]
* Command: !ban
* Syntax: !ban {tagUser} {reason}
* Tip: Reason is a required field

## [Rule Display]
* Command: !rule
* Syntax: !rule {name}
* Tip: Rules range from 1-6 or spam

## [Warframe Rule Display]
* Command: !wrule
* Syntax: !rule {name}
* Alt: !warframeRule, !wRule, !wrframeRule
* Tip: Rules range from 1-4 or spam

## [Clear Messages]
* Command: !clear
* Syntax: !clear{amount}
* Tip: Range has to be between 1 to 100 and cant be older than 14 days. Restricted to Moderators + Administrators

## [Give Role]
* Command: !giverole
* Syntax: !giverole {@username} {Rank Name}
* Tip: Ranks are Case Sensitive! - Restricted based on your role.

## [Remove Role]
* Command: !removerole
* Syntax: !removerole{@username} {Rank Name}
* Tip: Ranks are Case Sensitive! - Restricted based on your role.

## [Update Tags]
* Command: !updatetag
* Syntax: !updatetag
* Alt: !ut
* Tip: Adds tags to user/ New users now by default receive tags.(tags include: Cosmetics/Games/Other)

# Bot Commands User Profile

## [Create Profile]
* Command: !pcreate
* Syntax: !pcreate
* Alt: !cp
* Tip: Creates user profile (connects to database to perform this action)

## [Check Profile]
* Command: !pcheck
* Syntax: !pcheck or !pcheck {username}
* Alt: !pc
* Tip: Checks user profile if one already exists.

## [Check Balance]
* Command: !balance
* Syntax: !balance or !balance {username}
* Alt: !bal, !pbal, !pbalance, !bal
* Tip: Checks users current coins.

## [Profile Help]
* Command: !phelp
* Syntax: !phelp
* Tip: Displays all commands for user profile.

## [Add Region]
* Command: !pregion
* Syntax: !pregion {Region Name}
* Alt: !paddregion, !pr
* Tip: Acceptible regions are EU, NA, OCE, SA, AS, AF, AN

## [Add Sex]
* Command: !psex
* Syntax: !pregion {Sex Name}
* Alt: !paddsex, !ps
* Tip: Acceptible regions are M, F, O

## [Add Balance]
* Command: !paddbalance
* Syntax: !paddbalance {username} {amount}
* Alt: !paddb
* Tip: Adds balance to existing amount, Administrator only command.

## [Remove Balance]
* Command: !psubbalance
* Syntax: !psubbalance{username} {amount}
* Alt: !pbs, !removebalance
* Tip: Removes balance to existing amount, Administrator only command.

## [Set Balance]
* Command: !psetbalance
* Syntax: !psetbalance{username} {amount}
* Alt: !pset, !psetb
* Tip: Sets balance to existing amount, Administrator only command.

# Bot Commands Shop System

## [Buy]
* Command: !buy
* Syntax: !buy {Role Name}
* Tip: (Case sensitive, do not use @ symbol for the role just the name.

# Bot Functions

## [Anti-Advertisement]
* Trigger: discord.gg / link.clashroyale.com/invite/clan
* Result: Removes any links that contain such url(there are exceptions for our own links)

## [Delete Messages]
* Trigger: !
* Result: Any command that starts with ! is removed after 2seconds

## [Private-Messaging]
* Trigger: On Server Enter
* Result: User receives direct message by the bot

## [On User Enter/Leave]
* Trigger: User Joining/Leaving the server
* Result: Welcome message for new users / Logging for user that left in "logger_leave" channel

## [Command Logger]
* Trigger: !
* Result: Logs any message that contains ! as first character

## [Automatic Points]
* Trigger: 6 Hours
* Result: Every 6 hours user retrieves 50 points towards their user profile.

