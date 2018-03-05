## Obtains data of the fantasy season so far

**Initialization:**

* Class `SeasonData` takes the following params:
    * Region (i.e. na)
    * Fantasy season number (starting from 1 to whatever is the current season of fantasy)

**As of Spring 2018, the current fantasy season is at 16, so that would be the highest season to input.**

**Note: The fantasy season number is not to be mistaken for the season number that which league of legends is in.**

The regions that the API supports is what lolesports is shown to display for fantasy options which is the following regions:

`na, lan, las, euw, eune, oce`

```python
>>> from fantasyleague import SeasonData
>>> test = SeasonData("na", "16)
```

There's not much else to do with a `SeasonData` object, however it's needed for `PlayerData`.

[**See `PlayerData` documentation here**](https://github.com/kodycode/Fantasy-LCS-API-Wrapper/wiki/PlayerData)

------------