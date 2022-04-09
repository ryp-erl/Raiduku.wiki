# How to use this addon?

When you switch looting to `Master Loot`, you'll have a message informing you that this addon is now active:

![rdk_enabled_chat_info](https://github.com/ryp-erl/assets/blob/main/Raiduku/rdk_enabled_chat_info.png?raw=true)

## The Recycler

The `Recycler` will be the player receiving unwanted loots to be disenchanted, and also all the common and rare loots that you'd like to be automatically attributed to this player.

Running `/rdk config` allows you to change the `Recycler` by choosing one player in the list of the current roster. It also allows you to choose if you want to auto-award common items and/or rare items to the `Recycler`.

## Additional Window

When looting a boss or linking a item in your bag that you can trade, a new window is displayed. You can drag it, move it around. You can also close it and completely ignore if you don't want to use it in a particular case. Again, this addon is designed to not be intrusive and break everything when you want to ignore it. And when you attribute manually, it will ask you if you want to log the attribution to be exported later for [thatsmybis.com](https://thatsmybis.com/).

## Attribute Now or Later

When looting a boss, you have two buttons:

- `Now`: to attribute the loots immediately.
- `Later`: to automatically loot everything and attribute later.

When you choose to attribute later, you just need to link the item in the chat (`Shift+Left Click`) and the addon will display its window.

## Plus System

After the window is displayed, any player can type a `+1`, `+2` or `+3` in the chat and the addon will list and order them.

You can then click on `Ask for rolls` to display a raid warning with their names and the addon will keep track of their rolls, order them and put the winner on top.

And now you can click on `Award loot` to automatically attribute the loot to the winner.

![rdk_plus_system_1](https://github.com/ryp-erl/assets/blob/main/Raiduku/rdk_plus_system_1.gif?raw=true)

![rdk_plus_system_2](https://github.com/ryp-erl/assets/blob/main/Raiduku/rdk_plus_system_2.gif?raw=true)

## Prios

If you are using [thatsmybis.com](https://thatsmybis.com/), you can export prios information and this addon will support to export types: Prios and TMB Tooltips.

Run `/rdk prios`, copy and paste your data in the edit box and click `Import and override`. This import window will display how many prios has been found, the last time you did an import and how many prios was imported.

![rdk_import_tmb_prios](https://github.com/ryp-erl/assets/blob/main/Raiduku/rdk_import_tmb_prios.gif?raw=true)

Now, when looting a boss or linking a item, it will display the prios for this item by listing only the players that are in the list and the roster, and also list them in the chat.

![rdk_tmb_prios_announced](https://github.com/ryp-erl/assets/blob/main/Raiduku/rdk_tmb_prios_announced.png?raw=true)

You can simply click on `Award Prio` to attribute the item to prioritized player.

![rdk_tmb_prios](https://github.com/ryp-erl/assets/blob/main/Raiduku/rdk_tmb_prios.png?raw=true)

## SoftRes

If you are using [softres.it](https://softres.it/), you can export softres information using `Copy WeakAura Data`.

Run `/rdk softres`, copy and paste your data in the edit box and click `Import and override`. This import window will display how many softres has been found, the last time you did an import and how many softres was imported.

![rdk_import_tmb_prios](https://github.com/ryp-erl/assets/blob/main/Raiduku/rdk_import_tmb_prios.gif?raw=true)

## Export

You can export the loot attribution history by running `/rdk export`. Select on or multiple dates to display the complete history in CSV that you can then copy and paste on [thatsmybis.com](https://thatsmybis.com/).