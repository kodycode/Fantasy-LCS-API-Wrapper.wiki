## Obtains data of the LCS season so far

**Initialization:**

* Class `SeasonData` takes the following params:
    * Region (i.e. na)
    * Season number (starting from 1 to whatever is the current season)

The regions that the API supports is what lolesports is shown to display for fantasy options which is the following regions:

`na, lan, las, euw, eune, oce`

```python
>>> from fantasyleague import SeasonData
>>> test = SeasonData("na", "16)
```

There's not much else to do with a `SeasonData` object, however it's needed for `PlayerData`.

[**See `PlayerData` documentation here**](https://github.com/kodycode/Fantasy-LCS-API-Wrapper/wiki/PlayerData)