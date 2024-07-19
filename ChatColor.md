# Menu

## Important!
The **Name** and **Item** must be the same. (Spaces in the **Name** are replaced with "_" when compared to the **Item** and everything is changed to lower case).\
Permissions vary according to the **Item** name, for example, if we change it to "RED", the permission would become tchat.chatcolor.red.

It is possible that more items can be added to the menu, **I have not tested it!**.

``` yaml
red: # <- Item
  id: "&c"
  material: "RED_WOOL"
  amount: 1
  slot: 19
  name: "&cRED" # <- Name
  lore-perm:
    - "&aYou have permission to use this format"
  lore-no-perm:
    - "&cYou do not have permission to use this format"
```

# Default permissions
[Read this](https://github.com/TectHost/TChat/wiki/ChatColor#important)

|  Color | Permission  	|
|---	|---	|
| Black |  tchat.chatcolor.black |
| Dark Blue |  tchat.chatcolor.dark_blue |
| Dark Green |  tchat.chatcolor.dark_green |
| Dark Aqua |  tchat.chatcolor.dark_aqua |
| Dark Red |  tchat.chatcolor.dark_red |
| Dark Purple |  tchat.chatcolor.dark_purple |
| Gold |  tchat.chatcolor.gold |
| Gray |  tchat.chatcolor.gray |
| Dark Gray |  tchat.chatcolor.dark_gray |
| Blue |  tchat.chatcolor.blue |
| Green |  tchat.chatcolor.green |
| Aqua |  tchat.chatcolor.aqua |
| Red |  tchat.chatcolor.red |
| Light Purple |  tchat.chatcolor.light_purple |
| Yellow |  tchat.chatcolor.yellow |
| White |  tchat.chatcolor.white |
| Bold |  tchat.chatcolor.bold |
| Strikethrough |  tchat.chatcolor.strikethrough |
| Underline |  tchat.chatcolor.underline |
| Italic |  tchat.chatcolor.italic |