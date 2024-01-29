# What is the shop?

# Where to use the shop?
The shop is currently only support in Descent Mode of Valkyrie.

# How to use the shop?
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