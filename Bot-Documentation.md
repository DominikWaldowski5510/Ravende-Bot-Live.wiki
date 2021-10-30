# Bot Commands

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
* Syntax: !rule {amount}
* Tip: Range has to be between 1 to 100 and cant be older than 14 days. Restricted to Moderators + Administrators

## [Give Role]
* Command: !giverole
* Syntax: !giverole {@username} {Rank Name}
* Tip: Ranks are Case Sensitive! - Restricted based on your role.

## [Remove Role]
* Command: !removerole
* Syntax: !removerole{@username} {Rank Name}
* Tip: Ranks are Case Sensitive! - Restricted based on your role.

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
