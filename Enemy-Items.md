# Info
`enemy_items_api.merlon`

This mod allows enemies to hold, and use items/badges.

By default, the patch **does NOT** actually provide support for vanilla items to be used by enemies (aside from Life Shrooms), and it does not add AI to enemies to actually use any items. This might be added with additional mods in the future, or you can add this support yourself.

## Config
The config options are stored in `src/enemy_items/config.h`.

Here, you can change how many items an enemy can have at once (default = 5).

## Adding enemy support
To make an enemy have and use items, you'll need to edit their scripts.

First, you'll need to import the mod's api in your file:
```c
#include "enemy_items/api.h"
```

### Define items
In your `init` script, you can add function calls to the mod's api to add items to your enemy.
```c

// this array is a weighted list storing possible items this enemy could get, which we will use in the init script.
// simply defining this list does nothing, and it can also be named any way you want.
// the array **must** end with an entry with .itemID = ITEM_NONE, to mark the end of the array.
// if you want the enemy to always have an item, you can set the .weight of that final entry to 0.
static ItemChance item_chances[] = {
    {
        .itemID = ITEM_MUSHROOM,
        .weight = 3,
    },
    {
        .itemID = ITEM_LIFE_SHROOM,
        .weight = 1,
    },
    {
        .itemID = ITEM_NONE,
        .weight = 4,
    }
};

EvtScript N(init) = {
    // normal init code
    EVT_CALL(BindTakeTurn, ACTOR_SELF, EVT_PTR(N(takeTurn)))
    EVT_CALL(BindIdle, ACTOR_SELF, EVT_PTR(N(idle)))
    EVT_CALL(BindHandleEvent, ACTOR_SELF, EVT_PTR(N(handleEvent)))

    // simplest choice: always gives the enemy a mushroom
    // the last 3 args are the offset of the item relative to the enemy's homePos
    EVT_CALL(EnemyItems_AddItem, ACTOR_SELF, ITEM_MUSHROOM, EVT_FLOAT(14.0), EVT_FLOAT(0.0), EVT_FLOAT(-1.0))
 
    // in this case, we're using the 'item_chances' array we defined earlier, to pick a random item (or a lack of it).
    // notice how this item has the same offset as the last call. This is fine, as the mod will automatically move items around when the enemy has multiple.
    EVT_CALL(EnemyItems_AddRandomItem, ACTOR_SELF, (s32)&item_chances, EVT_FLOAT(14.0), EVT_FLOAT(0.0), EVT_FLOAT(-1.0))

    EVT_RETURN
    EVT_END
};
```

### Defining AI
Just adding items to the enemy will do nothing if you don't add AI that will choose when to use them.

The simplest way to add an AI is to add a bit more code at the start of the 'takeTurn' script:
```c
EvtScript N(takeTurn) = {
    EVT_EXEC_WAIT(EnemyItems_TryUseHeldItem_WithAI)
    // 'EnemyItems_TryUseHeldItem_WithAI' returns a value on LVar0 indicating whether an item was used or not
    EVT_IF_NE(LVar0, 0)
        EVT_RETURN
    EVT_END_IF
    
    // rest of your script
```
This built-in AI is rather simple, but at least it doesn't waste Life Shrooms :p
If you want to write your own AI, you can call `EnemyItems_TryUseHeldItem`, which will always use the first available item (it also returns a value on LVar0 indicating whether it used an item or not). You can then write the rest of the AI yourself.
If you want even more control, you can call `EnemyItems_GetHeldItem(actorID, index, out var itemID, out var itemEntityID)` to get information about which items the enemy is holding, then execWait the script `EnemyItems_UseHeldItem` after putting the index of the item you want to use on `LVar8`.

Keep in mind that when an enemy uses an item, **a lot** of LVar's get used behind the scenes, so it's best to assume that all LVar's got changed to something random.

## Adding item support
Each item which has its own .c file needs additional handling for it to be used by enemies properly.

First, include the mod's api:
```c
#include "enemy_items/api.h"
```

Then, in the item's `EVS_UseItem` script, you'll need to add more code. If your item is purely a healing item, this is as simple as:
```c
EvtScript N(EVS_UseItem) = {
    EVT_CALL(EnemyItems_IsCalledByEnemy, LVarD) // the first arg specifies which LVar to store the output value of the function to.
    EVT_IF_EQ(LVarD, 1)
        EVT_EXEC_WAIT(EnemyItems_UseHealingItem) // built-in script which handles specifically healing items
        EVT_RETURN
    EVT_END_IF

    // the rest of the script
```
Otherwise, you'd have to either add a new script specifically for your item, or simply adjust the existing item scripts instead.
Note that you don't need to handle removing the item from the enemy's inventory here - this is already done before your item script gets called.
The animation for the item appearing above the enemy's head is also done before this script.
You can use `ACTOR_SELF` to refer to the enemy using the item.

## Adding Badge support
The mod provides 2 functions for easier badge support:
```c
// counts the amount of items with a given itemID
s32 enemy_items_count_items_with_id(Actor* actor, s32 itemID);
// counts the amount of items with a given moveID
s32 enemy_items_count_items_with_move_id(Actor* actor, s32 moveID);
```
Outside of that, you're on your own - you have to find the right places to add code to handle the effects of the badge.