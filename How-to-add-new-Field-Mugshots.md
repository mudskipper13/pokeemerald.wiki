In this guide, we'll use this Cynthia sprite as the new mugshot.

![image](https://github.com/user-attachments/assets/f3536415-7a0e-4f36-ae6b-5d5d5c13c593)

0. Add a folder called `name` inside `graphics/field_mugshots/`, where `name` is your character's name e.g. `graphics/field_mugshots/cynthia`. After doing so, we'll save the sprite inside that as `normal.png`.

1. Add a new constant called something like `MUGSHOT_CYNTHIA` and increase the value of `MUGSHOT_COUNT` by one or so depending on how many mugshots you're trying to add at once in `include/constants/field_mugshots.h`, like so:
```diff
#define MUGSHOT_TEST  1
+#define MUGSHOT_CYNTHIA 2
-#define MUGSHOT_COUNT 2
+#define MUGSHOT_COUNT 3
```

2. In `src/data/field_mugshots.h`, add the INCBIN(s) for the sprite(s) after `sFieldMugshotPal_TestAlt`. Make sure that you make the INCBIN similar to the other INCBINs here (u32 and .4bpp.lz for graphics, u16 and .gbapal for palettes)
```diff
static const u32 sFieldMugshotGfx_TestNormal[] = INCBIN_U32("graphics/field_mugshots/test/normal.4bpp.lz");
static const u32 sFieldMugshotGfx_TestAlt[] = INCBIN_U32("graphics/field_mugshots/test/alt.4bpp.lz");
static const u16 sFieldMugshotPal_TestNormal[] = INCBIN_U16("graphics/field_mugshots/test/normal.gbapal");
static const u16 sFieldMugshotPal_TestAlt[] = INCBIN_U16("graphics/field_mugshots/test/alt.gbapal");
+// Cynthia
+static const u32 sFieldMugshotGfx_CynthiaNormal[] = INCBIN_U32("graphics/field_mugshots/cynthia/normal.4bpp.lz");
+static const u16 sFieldMugshotPal_CynthiaNormal[] = INCBIN_U16("graphics/field_mugshots/cynthia/normal.gbapal");
```

3. Still inside `src/data/field_mugshots.h`, add a new entry of mugshot for Cynthia in the `sFieldMugshots` array after `MUGSHOT_TEST`.
```diff
...
    [MUGSHOT_TEST] =
    {
        [EMOTE_NORMAL] =
        {
            .gfx = sFieldMugshotGfx_TestNormal,
            .pal = sFieldMugshotPal_TestNormal,
        },

        [EMOTE_ALT] =
        {
            .gfx = sFieldMugshotGfx_TestAlt,
            .pal = sFieldMugshotPal_TestAlt,
        },
    },
+
+    [MUGSHOT_CYNTHIA] =
+    {
+        {
+            .gfx = sFieldMugshotGfx_CynthiaNormal,
+            .pal = sFieldMugshotPal_CynthiaNormal,
+        },
+    },
};
```

4. Go to `charmap.txt` and add your new mugshot constant(s), it should have the same value as their respective `MUGSHOT_x` define constants. If you have a mugshot with an id exceeding 9 (nine), use hexadecimal number, basically following the syntax of other constants that already exists there. (This is technically entirely optional, but it is convinient instead of writing something vague like `{CREATE_MUGSHOT 1 2}`)
```diff
...
@ mugshot stuff begins

MUGSHOT_TEST = 01
+MUGSHOT_CYNTHIA = 02

EMOTE_NORMAL = 00
EMOTE_ALT = 01

@ mugshot stuff ends
...
```

And that should be it! Now to spawn the mugshot, do something like this in your desired script:
```
...
	createfieldmugshot MUGSHOT_CYNTHIA @ spawn the needed mugshot
	... other stuff ...
	destroyfieldmugshot @ once you're done showing the sprite, destroy it
...
```
Or alternatively spawn it directly to the string you want the mugshot to show, your choice:
```
...
    ... other stuff ...
    .string "{CREATE_MUGSHOT MUGSHOT_CYNTHIA EMOTE_NORMAL}"
    ... other stuff ...
...
```
(poryscript should also be similar to this!)

In-game result:

![image](https://github.com/user-attachments/assets/53eeb39c-31a2-4352-8e8a-c20ced2c7bb1)