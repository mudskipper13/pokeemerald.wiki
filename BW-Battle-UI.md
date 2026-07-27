# Description
A complete reimagine of the Battle User Interface from Pokemon Black/White 1 in GBA, then backported onto Pokemon Emerald.

# Features
- *Huge Graphical Overhaul*, both Action Box and Moves Menu no longer uses plain window frames and uses completely customized graphics instead;
- *Configurable*, existing expansion configs for specific elements are also respected;
- *Self Contained*, most other branches may directly change the underlying code or adds unrelated changes. This branch carefully stubs existing functionality w/ its own things in order to minimalized conflicts and made easy to incorporate the user's custom Battle UI.

# Usage

## How to Get It
```sh
$ git remote add mudskip https://github.com/mudskipper13/pokeemerald.git
$ git pull mudskip feature/bwBattleUI
```

## How to Configure It
Go to `include/config/bw_battle_ui.h` for starters, then set the configs to either `TRUE` or `FALSE` as you need. E.g.
```diff
-#define BW_BATTLE_UI_WINDOW_SPRITES (TRUE)  // Both Last Used Ball and Move Description trigger sprites are handled here.
+#define BW_BATTLE_UI_WINDOW_SPRITES (FALSE) // Both Last Used Ball and Move Description trigger sprites are handled here.
```
Do note to NEVER touch the `#error` safeguards right below the configs. **Remove them as a LAST RESORT, not as a SOLUTION!**

## How to Use as a Base
This feature branch modifies how certain UI elements is handled than vanilla, so a guidance is a must. Below are basic notes to keep in mind before jumping into editing the UI elements itself.

### General Editing Notes
Graphics data, such as `.png`, `.pal`, and `.bin`, are found inside the `graphics/battle_interface/bw/` folder. The graphics data mentioned below will not mention this folder explicitly, but it'll most likely refer to a graphics file stored in said folder.

Const data, such as `INCGFX/INCBIN` and text strings, are kept inside `src/data/bw_battle_ui.h` for tidy-ness.

Despite there being lots of `.gbapal` defined within `src/data/bw_battle_ui.h`, most of it is not necessary. The duplicated nature of them do allow for more flexibility for the end user, though hardware constraints need to be kept in mind still. Below are the table for the corresponding palette for each UI elements:
|Image|Palette|
|-|-|
|`ability_pop_up.png`|`ability_pop_up.png`|
|`actionbox.png`|`textbox_0.pal`|
|`ball_caught_indicator.png`|`healthbox_singles_player.png`|
|`ball_display.png`|`ball_display.png`|
|`ball_status_bar.png`|`ball_display.png`|
|`burst_trigger.png`|`z_move_trigger.png`|
|`cursor.png`|`cursor.png`|
|`expbar.png`|`healthbox_singles_player.png`|
|`healthbox_doubles_opponent.png`|`healthbox_singles_player.png`, `status.pal`[^1]|
|`healthbox_doubles_player.png`|`healthbox_singles_player.png`, `status.pal`[^1]|
|`healthbox_end_frames.png`|`healthbox_singles_player.png`|
|`healthbox_safari.png`|`healthbox_singles_player.png`, `status.pal`[^1]|
|`healthbox_singles_opponent.png`|`healthbox_singles_player.png`, `status.pal`[^1]|
|`healthbox_singles_player.png`|`healthbox_singles_player.png`, `status.pal`[^1]|
  |`hpbar.png`|`hpbar.png`|
|`hpbar_anims.png`|`hpbar.png`|
|`last_used_ball_l.png`|`textbox_0.pal`|
|`last_used_ball_r.png`|`textbox_0.pal`|
|`level_up_banner.png`|`level_up_banner.png`|
|`mega_trigger.png`|`mega_trigger.png`|
|`move_info_l.png`|`textbox_0.pal`|
|`move_info_r.png`|`textbox_0.pal`|
|`movebox.png`|`movebox.png`, `movebox_types.png`[^2]|
|`movebox_z.png`|`movebox.png`, `movebox_types.png`[^2]|
|`tera_trigger.png`|`tera_trigger.png`|
|`textbox.png`|`textbox_0.pal`, `textbox_1.pal`[^3]|
|`z_move_trigger.png`|`z_move_trigger.png`|

[^1]: `status.pal` is being used to store the colors of the embedded statuses, instead of them being defined within C code like Vanilla did.
[^2]: The reason why `movebox_types.png` is NOT a `.pal` instead is to help visualize how the color(s) would look w/ `movebox.png`, more details are listed [here](#move-box).
[^3]: This `.pal` is not used by this Battle UI's new elements, it's there for "compatibility" w/ vanilla. No reason to edit it though.

## UI Elements
With allat out of the way, below are extra specific notes for certain elements.
- [Textbox](#textbox)
- [Action Box](#action-box)
- [Move Box](#move-box)
- Health Box
- Misc.

### Textbox

![battle_intro](pics/bw_battle_ui/battle_intro.png)

### Description
The *Textbox* refers to a UI element that sits at the bottom of the screen, typically used to print text of what's going on within the battle. Unlike other UI elements, the *Textbox* will always appear regardless of the battle status.

This element is gated behind the `BW_BATTLE_UI_TEXTBOX` config, so it'll return to Emerald's *Textbox* when set to `FALSE`.

![vanilla_textbox](pics/bw_battle_ui/vanilla_textbox.png)

**Do note this config is required to be set to `TRUE` for the `BW_BATTLE_UI_INPUTBOX` config.** The compiler will throw an error if `BW_BATTLE_UI_INPUTBOX` is set to `TRUE` while `BW_BATTLE_UI_TEXTBOX` is set to `FALSE`.

### Editing Notes

`textbox.png`, `textbox_0.pal`. and `textbox.bin` are the sources of the in-game graphics. You can use whatever image editor (w/ palette support) for the `.png`/`.pal`, but you need to use Tilemap Studio for the `.bin`.

When editing either files, you may notice there are lots of magenta-colored tiles. **Do NOT touch them, especially w/ `BW_BATTLE_UI_INPUTBOX` set to `FALSE`!** These are where the generic text window are going to be loaded into. They're used for vanilla's *Input/Move Menu* and also the Yes/No prompt.

In a similar note, **don't touch the arrow-looking tiles, especially if you have `BW_BATTLE_UI_INPUTBOX` set as `FALSE`**. These are used by vanilla as a cursor for both Action Box and Move Box.

`textbox_1.pal` is not used, it only exists for "compatibility" reason. And even then, it'd get overwritten by another palette anyways.

### Action Box

![action_box](pics/bw_battle_ui/action_box.png)

### Description
The *Action Box* refers to the element that lets the Player do certain actions within a turn, such as
- Command a Pokemon to use a Move
- Switch out a Pokemon in the field w/ another Pokemon in their party
- Use an Item to do various things, such as healing their Pokemon, or catching the wild Pokemon
- Running away to end the battle

This feature branch offers a complete graphics overhaul for the Action Box instead of just using plain ol' player-customized window borders.

This menu is gated behind the config `BW_BATTLE_UI_INPUTBOX`. If set to `FALSE`, it'll be replaced with gen 3's (bland) version of it.

![vanilla_action_box](pics/bw_battle_ui/vanilla_action_box.png)

### Editing Notes

`actionbox.png` is the image that is used for the Action Box itself, NOT `textbox.png`. At least, it's no longer placed there anymore in favor of modularity w/ the configs.

By default, the text for each actions is not "hardcoded" within the image but instead printed as in-game texts at runtime. This is to allow the user to freely edit the text without having to manually redraw `actionbox.png` over and over when they need to. This also allows customized texts for certain Battles, such as when inside the Safari Zone! The text array to edit is `sBWBattleUI_ActionBoxFields`.
  - Be aware that lowercase characters are not supported by default, they're deliberately not included for the style of this Battle UI.  So only do uppercase unless you'd like to define the lowercase characters yourself.

The font used by Action Box is located at `graphics/fonts/latin_battle_ui_elements.png`. For the most generic usecase, such changing the `Bag` text into `Items`, you don't need to edit this file. Certain characters such as umlauts are also deliberately not baked in, though. With the exception of `É` for the `POKÉMON` text.

### Move Box

![move_box](pics/bw_battle_ui/move_box.png)

### Description

*Move Menu* refers to the interface that lets the Player choose a Move for their Pokemon to use.

Similar to [*Action Box*](#action-box), this menu is also given a similar graphical overhaul treatment. Existing `pokeemerald-expansion` configs related to this menu should work, with the exception of `B_MOVE_REARRANGEMENT_IN_BATTLE` in order to match gen 5 behavior.

This menu is also gated behind the `BW_BATTLE_UI_INPUTBOX` config, so it'll return to vanilla's method when set to `FALSE`.

![vanilla_move_box](pics/bw_battle_ui/vanilla_move_box.png)

### Editing Notes

Currently, there's two forms of Move Menu;
  1. Default 4 move slots for most use cases (`movebox.png`)
  1. One beeg move slot for the Z Move gimmick (`movebox_z.png`)

Their difference is mostly what move data they're referencing, and the size of move slot as well. Other things related to the movebox's graphics interface, such as how the Type-dependent colors, are handled dynamically.

Each move slots may have different coloring depending on the type of the move. You can edit them in `movebox_types.png`. The order of the types depends on the `enum Type` in `include/constants/pokemon.h`, and each type is given 3 colors in total, ordered from the darkest to the brightest. It is deliberately made as a `.png` to allow the user to easily see the resulting colors instead of having to manually save as `.pal` and recompile each time an edit is made. It is inserted to the game as a `.gbapal`, though.

When editing either of the two `movebox` images, it's good to keep in mind what each palette index is used for. Below is a table of each indexes and their purpose.
|Palette Index|Purpose|
|-|-|
|0|Transparency|
|1-4|Text Color used depending on the amount of PP left.<br>Here are the rough percentages:<br><ul><li>1 = <50%</li><li>2 = <30%</li><li>3 = <10%</li><li>4 = >50%</li></ul>|
|5-8|Unused, free to use|
|9|Color of the UI's theme|
|10-12|Default colors for the type-dependent colors, they'll be injected here|
|13-15|Colors of the UI's theme, misc. Text Colors|

### Healthbox

![action_box](pics/bw_battle_ui/action_box.png)

### Description
The *Healthbox* refers to the UI element that represents a Pokemon's condition, such as:
- Its general info, such as its nickname, exp, and level
- Remaining HP until fainted
- Current status condition, such as paralysis
- Gimmick icon when the Pokemon's Mega/Dynamax/Tera is activated

Each Pokemon in the battle has their own *Healthbox*. With the exception of Safari Zone battles, where the player side's "*Healthbox*" is used as the counter of the player's remaining Safari Balls instead.

This element is controlled by the `BW_BATTLE_UI_HEALTHBOX` config. When set to `FALSE`, the *Healthbox* element returns to Emerald's graphics.

![vanilla_healthbox](pics/bw_battle_ui/vanilla_healthbox.png)

### Editing Notes

The following table shows files that are related to *Healthbox* and their purpose.
|Image|Purpose|
|-|-|
|`healthbox_singles_player.png`, `healthbox_singles_opponent.png`|*Healthbox* for Singles-formatted sides (1v1, 1v2, 2v1)|
|`healthbox_doubles_player.png`, `healthbox_doubles_opponent.png`|*Healthbox* for Doubles-formatted sides (2v2, 1v2, 2v1)|
|`healthbox_end_frames.png`|Misc. tiles used to restore a *Healthbox*'s image state, such as when removing a status condition|
|`hpbar.png`|Head of the HP Bar (`HP\|`)|
|`hpbar_anims.png`|Animation tiles for each HP states, all of which uses 8 different frames. Here are said states:<br><ul><li>None: 0%</li><li>Red: <20%</li><li>Yellow: <50%</li><li>Green: >50%</li></ul>|
|`status.pal`|Where the colors of each status conditions are stored, for ease of insertion|

If you've inserted a customized Battle UI before, you may notice there are no `status*.png` images to be found. This is because this feature branch handles them differently; every status icons are now stored as a character font inside `graphics/fonts/latin_battle_ui_elements.png`! Below is a table of what each palette index inside the font image is used for the status icons.
|Palette Index|Purpose|
|-|-|
|0|Transparency|
|1|Foreground, for the status' color|
|2|Shadow|
|3|Background, for the color of the status' text|
|4|Accent, for small anti-aliasing|

Speaking of which, this is what each palette index inside the `healthbox` images are used for.
|Palette Index|Purpose|
|-|-|
|0|Transparency|
|1-3|Main text colors for most strings|
|4-7|Colors used by the *Healthbox* image itself, some are used for the status icons' (besides foreground color)| 
|8-9|Text colors for the `Lvl` and `EXP` string|
|10|Foreground color for the female gender string|
|11|Foreground color for the male gender string|
|12-15|Where the foreground color for the status icons' of each battlers in the field is stored|

And here's another for the `hpbar` images
|Palette Index|Purpose|
|-|-|
|0|Transparency|
|1-9|Colors used by the images itself, not all of them are used|
|10-11|Colors for >50% HP|
|12-13|Colors for <50% HP|
|14-15|Colors for <20% HP|
