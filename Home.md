# Getting Started with TeamDynamix and PowerShell

## Configuration
To use the TeamDynamix-PowerShell tool in a new environment, it must be configured. As of version 2.0, you'll need to edit the Configuration.psd1 file using your favorite text editor. The included version of the file has sample settings. The settings you must set are:

* DefaultEmailDomain
* DefaultAssetCIsApp
* DefaultTicketingApp
* DefaultPortalApp
* DefaultTDPortalBaseURI
* DefaultTDPortalPreviewBaseURI

**DefaultEmailDomain** - This is the email address domain used for your users. Currently, this module assumes that all users share a common email domain (what comes after the @ in an email address). Most commands will work correctly if this is not true, but a few will have errors. So, set something sensible here, even if it's not always true.

**DefaultAssetCIsApp** - This is the name of the default assets application that will be used for asset commands if the app isn't otherwise specified. You can find the name of the app in the TeamDynamix admin console, under _Applications_. Choose the one that you'll use the most frequently.

**DefaultTicketingApp** - This is the name of the default ticketing application that will be used for ticket commands if the app isn't otherwise specified. You can find the name of the app in the TeamDynamix admin console, under _Applications_. Choose the one that you'll use the most frequently.

**DefaultPortalApp** - This is the name of the default portal application that would be used for portal commands if TeamDynamix implemented any. At this time, it's used in an experimental module for syncing and configuring user accounts. The module won't load properly without this being set, so choose a portal app from the TeamDynamix admin console, under _Applications_.

**DefaultTDPortalBaseURI** - This is the URL for your production instance of TeamDynamix.

**DefaultTDPortalPreviewBaseURI** - This is the URL for your preview instance of TeamDynamix, when it is available.

Other settings should be left alone as they are used for other, currently experimental, portions of the code, usually related to asset and user management.

## Load the module
Import the module with:  
`Import-Module TeamDynamix`

Additional options for importing the module can be found in the README.md file. 

## General use notes
PowerShell uses a verb-noun naming convention for commands. As a result, it is often possible to infer what a commands does from its name. For example `Get-TDUser` will return a list of users.

To find out what commands are available in the current version of this module, type:  
`Get-Command -Module TeamDynamix`

To get help on a specific command, issue `Get-Help command` (note that `Get-Help` can be abbreviated as `Help`). For example, the following will display information regarding getting TeamDynamix user information:  
`Help Get-TDUser`  
Because this module currently relies on comment-based help, dynamic parameters don't appear in the help text. To discover these "hidden" parameters, either use the `Start-GUI` command which shows all option in its _Execute_ function, or let Intellisense assist you by typing the command followed by a space, then hyphen, then tab through all possible parameters. Creating XML help files has suddenly become a priority.

**Warning**  
As my associate Bob Black of Miami University once said, "_Automation can break things very quickly._"  
Using this tool, it is very easy to make vast changes that can be difficult to fix if it turns out they weren't what was intended. When using any command that starts with something other than, "Get-", be especially careful. "Get-" commands generally don't modify the TeamDynamix environment, nearly all the other commands do. Commands that begin with names like "New-", "Set-", "Update-", "Enable-", "Disable-", "Add-", or "Remove-" should be used with caution and tested thoroughly in the sandbox environment before being employed in the production environment.

## Getting started with commands and reports
### Commands
A fun way to begin is to use the, still experimental, GUI interface. To get started, type `Start-TDGUI`. You'll see a window pop up labeled _TeamDynamix Task_. Click on _Command GUI_ and you'll be presented with a pull-down list of all available commands. Select any command and you can get help on the command by pressing _Help_. You can execute the command by pressing _Execute_. When executing a command, you'll be prompted to enter parameters (no dynamic parameters here, so you have to do all the typing). Output from the command will appear in the window. Note that these commands are real and not simulated, so tread carefully when making changes.

For real work, you'll want to use the command-line interface, since you can pipe output into other commands for more complex actions.

The most commonly-used commands are `Get-TDUser`, `Get-TDTicket` and `Get-TDAsset`. If you have a large environment and you're experimenting, consider using the -MaxResults command to limit the results returned. There's no reason to abuse the TeamDynamix system for testing. I'd suggest assigning results to a variable so you can look at them in detail, and not have page after page scrolling by on the screen. Try:  
`$Tickets = Get-TDTicket -MaxResults 5`  
`$Tickets | Out-GridView`

A gap in TeamDynamix's reporting is that it's difficult to get the Feed information. Following from the example above, it's easy to get the feed this way:  
`$Tickets.ID | Get-TDTicketFeed`

### Reports
`Get-TDOpenTicketActivity` - Used to get HTML reports of open/stale tickets for users, groups, and departments in a date range.  
`Get-TDTicketActivityCounts` - Used to get reports of ticket openings and closings during a time-interval, with a past comparison (default is the prior week). Also shows the basic ticket information in a GridView and will open selected tickets for closer inspection.  
`Get-TDReport` - Used to get reports created in TeamDynamix via the command-line. Use the _-WithData_ option to retrieve the actual report data.

