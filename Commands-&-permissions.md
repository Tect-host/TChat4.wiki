# Group permissions (groups.yml)
All groups have their own permission (two groups cannot have the same permission) except the default group, you can change the name of this group but it is not necessary that it has a permission (it can have it, but if the player has no group, it will take that group whether it has the permission or not).

# Permissions

|  Interaction 	| Permission  	|
|---	|---	|
| Bypass chat radius | tchat.bypass.chat-radius |
| Bypass command blocker | tchat.bypass.command_blocker.command (check config.yml), tchat.admin |
| Bypass command tab blocker | tchat.bypass.command_blocker.tab (check config.yml), tchat.admin |
| Bypass banned words | tchat.bypass.banned_words, tchat.admin |
| Bypass anti advertising | tchat.bypass.advertising (check config.yml), tchat.admin |
| Bypass anti cap | tchat.bypass.anticap, tchat.admin |
| Bypass PerWorldChat | tchat.bypass.pwc, tchat.admin |
| Bypass Chat Bridge | tchat.bypass.bridge, tchat.admin |
| Bypass grammar cap | tchat.bypass.grammar.cap (check config.yml) |
| Bypass grammar final dot | tchat.bypass.grammar.finaldot (check config.yml) |
| Bypass chat clear | tchat.bypass.chatclear |
| Bypass anti bot | tchat.bypass.antibot (check config.yml) |
| Bypass chat clear | tchat.bypass.chatclear |
| Bypass mute chat | tchat.bypass.mutechat |
| /msg | tchat.msg (check config.yml) |
| /reply | tchat.reply (check config.yml) |
| /chatclear | tchat.admin.chatclear |
| /mutechat | tchat.admin.mutechat |
| /broadcast | tchat.admin.broadcast, tchat.admin |
| /ignore | tchat.ignore, tchat.admin |
| /ping | tchat.ping, tchat.admin |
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
| /plugin | tchat.admin.plugin, tchat.admin |
| /helpop | tchat.helpop, tchat.admin |
| /bannedcommands | tchat.admin.bannedcommands, tchat.admin |
| /showitem | tchat.showitem |
| /list | tchat.admin.list |
| /calculator | tchat.admin.calculator |
| /chatcolor (color) | tchat.chatcolor.command.(color code, example: &2) |
| /player | tchat.player, tchat.admin, tchat.admin.player |
| /server | tchat.admin, tchat.admin.server |
| /socialspy | tchat.admin.command.social-spy, tchat.admin |
| /commandtimer | tchat.admin.commandtimer, tchat.admin |
| /seen | tchat.seen, tchat.admin.command.seen, tchat.admin |
| /nick | tchat.nick, tchat.admin |
| /stafflist | tchat.command.stafflist, tchat.admin |
| /realname | tchat.realname, tchat.admin |
|   /chat version	|  tchat.version, tchat.admin 	|
|   /chat reload	|  tchat.reload, tchat.admin 	|
| Colors | tchat.color.all, tchat.admin, [Permissions](https://github.com/TectHost/TChat/wiki/Commands-%26-permissions#colors) |
| ChatColor | tchat.chatcolor.all, tchat.admin, [Permissions](https://github.com/TectHost/TChat/wiki/ChatColor#default-permissions) |
| Appear in stafflist | tchat.staff, tchat.admin |
| SignColor | tchat.signcolor, tchat.admin |
| SocialSpy | tchat.social-spy, tchat.admin |
| Custom Command | tchat.customcommand.(command) |
| Channels | (check channel.yml), tchat.channel.all, tchat.admin |
| Receive HelpOp messages | tchat.admin.helpop, tchat.admin |
| [coords] chat placeholder | tchat.admin, tchat.placeholder.coords |
| [item] chat placeholder | tchat.admin, tchat.placeholder.item |

# Colors

|  Color | Permission  	|
|---	|---	|
| All | tchat.color.all |
| Black |  tchat.color.0 |
| Dark Blue |  tchat.color.1 |
| Dark Green |  tchat.color.2 |
| Dark Aqua |  tchat.color.3 |
| Dark Red |  tchat.color.4 |
| Dark Purple |  tchat.color.5 |
| Gold |  tchat.color.6 |
| Gray |  tchat.color.7 |
| Dark Gray |  tchat.color.8 |
| Blue |  tchat.color.9 |
| Green |  tchat.color.a |
| Aqua |  tchat.color.b |
| Red |  tchat.color.c |
| Pink |  tchat.color.d  |
| Yellow |  tchat.color.e |
| White |  tchat.color.f |
| Bold |  tchat.color.l |
| Strikethrough |  tchat.color.m |
| Underline |  tchat.color.n |
| Italic |  tchat.color.o |
