# Group permissions (groups.yml)
All groups have their own permission (two groups cannot have the same permission) except the default group, you can change the name of this group but it is not necessary that it has a permission (it can have it, but if the player has no group, it will take that group whether it has the permission or not).

# Permissions

|  Interaction 	| Permission  	|
|---	|---	|
|   /chat version	|  tchat.version, tchat.admin 	|
|   /chat reload	|  tchat.reload, tchat.admin 	|
| Bypass command blocker | tchat.bypass.command_blocker.command (check config.yml), tchat.admin |
| Bypass command tab blocker | tchat.bypass.command_blocker.tab (check config.yml), tchat.admin |
| Bypass banned words | tchat.bypass.banned_words, tchat.admin |
| Colors | tchat.color.all, tchat.admin, [Permissions](https://github.com/TectHost/TChat/wiki/Commands-%26-permissions#colors) |
| ChatColor | tchat.chatcolor.all, tchat.admin, [Permissions](https://github.com/TectHost/TChat/wiki/ChatColor#default-permissions) |
| Bypass anti advertising | tchat.bypass.advertising (check config.yml), tchat.admin |
| Bypass anti cap | tchat.bypass.anticap, tchat.admin |
| Channels | (check channel.yml), tchat.channel.all, tchat.admin |
| Bypass grammar cap | tchat.bypass.grammar.cap (check config.yml) |
| Bypass grammar final dot | tchat.bypass.grammar.finaldot (check config.yml) |
| /msg | tchat.msg (check config.yml) |
| /reply | tchat.reply (check config.yml) |
| Bypass chat clear | tchat.bypass.chatclear |
| Bypass anti bot | tchat.bypass.antibot (check config.yml)
| /chatclear | tchat.admin.chatclear |
| Bypass chat clear | tchat.bypass.chatclear |
| /mutechat | tchat.admin.mutechat |
| Bypass mute chat | tchat.bypass.mutechat |
| SocialSpy | tchat.social-spy, tchat.admin |
| /broadcast | tchat.admin.broadcast, tchat.admin |
| /ignore | tchat.ignore, tchat.admin |
| /ping | tchat.ping, tchat.admin |
| Custom Command | tchat.customcommand.(command) |
| /warning | tchat.admin.warning, tchat.admin |
| /poll vote | tchat.poll.vote, tchat.admin |
| /poll create | tchat.poll.create, tchat.admin |
| /rules | tchat.rules, tchat.admin |
| /print | tchat.admin.print, tchat.admin |
| /ignore list | tchat.ignore.list, tchat.admin |
| /announcement | tchat.admin.announcement, tchat.admin |
| /pl, /plugins | none |
| /help | none |
| /dc, /discord | none |
| /yt, /youtube | none |
| /tw, /twitter | none |
| /ts3, /teamspeak | none |
| /web, /website | none |
| /fb, /facebook | none |
| /tt, /tiktok | none |
| /ig, /instagram | none |
| SignColor | tchat.signcolor, tchat.admin |
| /plugin | tchat.admin.plugin, tchat.admin |
| /helpop | tchat.helpop, tchat.admin |
| Receive HelpOp messages | tchat.admin.helpop, tchat.admin |
| /bannedcommands | tchat.admin.bannedcommands, tchat.admin |
| /showitem | tchat.showitem |
| /list | tchat.admin.list |
| /calculator | tchat.admin.calculator |
| /chatcolor (color) | tchat.chatcolor.command.(color code, example: &2) |
| /player | tchat.player, tchat.admin, tchat.admin.player |
| /server | tchat.admin, tchat.admin.server |
| [coords] chat placeholder | tchat.admin, tchat.placeholder.coords |
| [item] chat placeholder | tchat.admin, tchat.placeholder.item |
| Bypass PerWorldChat | tchat.bypass.pwc, tchat.admin |
| Bypass Chat Bridge | tchat.bypass.bridge, tchat.admin |
| /socialspy | tchat.admin.command.social-spy, tchat.admin |
| /commandtimer | tchat.admin.commandtimer, tchat.admin |

# Colors

|  Color | Permission  	|
|---	|---	|
| Black |  tchat.color.black |
| Dark Blue |  tchat.color.dark_blue |
| Dark Green |  tchat.color.dark_green |
| Dark Aqua |  tchat.color.dark_aqua |
| Dark Red |  tchat.color.dark_red |
| Dark Purple |  tchat.color.dark_purple |
| Gold |  tchat.color.gold |
| Gray |  tchat.color.gray |
| Dark Gray |  tchat.color.dark_gray |
| Blue |  tchat.color.blue |
| Green |  tchat.color.green |
| Aqua |  tchat.color.aqua |
| Red |  tchat.color.red |
| Light Purple |  tchat.color.light_purple |
| Yellow |  tchat.color.yellow |
| White |  tchat.color.white |
| Bold |  tchat.color.bold |
| Strikethrough |  tchat.color.strikethrough |
| Underline |  tchat.color.underline |
| Italic |  tchat.color.italic |
