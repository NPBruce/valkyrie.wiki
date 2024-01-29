# What is the shop?

# Where to use the shop?
The shop is currently only support in `Descent` Mode of Valkyrie and not for `Mansions of Madness`.

# How to use the shop?
Valkyrie uses a system called <i>fame</i> to determine which items appear in the shop menus. There are different fame levels.

Every descent item in Valkyrie has a minimum and maximum fame level. The following fame levels exist:

1. insignifent (default level)
2. impressive
3. celebrated
4. heroic
5. legendary

See the following example of a build in item for details:

Lets assume fame has been set to the following levels

1. impressive = 2
1. celebrated = 12
1. heroic = 15
1. legendary = 20


```
[ItemCrossbow]
name={ffg:ITEM_CROSSBOW}
image="{import}/img/Item_Crossbow"
traits=ranged one_handed bow exotic act1
minfame=impressive
maxfame=celebrated
price=175
```

This item only appears if the heroes have reached the fame level `impressive` and will not appear anymore if the have reached higher level than `celebrated`. Therefore the heroes would not to have at least 2 and maximum 12 fame to see this item in the shop.

## Initializing fame system for a scenario
To be able to use the shop the fame system needs to be initiated correctly by settings base fame (`$%fame`) and the fame levels ($%fameimpressive, $`%famecelebrated`, `$%fameheroic`, `$%famelegendary`)  and the variable `$restock` needs to be set to `1` to force an initial restock stock of the shop.

The initial event should then look like this:

```
[EventStart]
operations=$%fame,=,2 $%fameimpressive,=,2 $%famecelebrated,=,6 $%fameheroic,=,12 $%famelegendary,=,16 $restock,=,1
display=false
buttons=1
event1=YourNextEvent
trigger=EventStart
```

## Open the shop


## Close the shop