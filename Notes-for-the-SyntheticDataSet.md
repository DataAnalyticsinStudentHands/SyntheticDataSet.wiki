## 1. Create Individuals

In general we are using the name and labels columns to extract the grouping factors (e.g. race, sex and age range). As a first step we pivot the original census tables from wide to long for all grouping factors and tracts.

### Sex, Age, Race (using B01001)

After reading about race distributions according to census [https://censusreporter.org/topics/race-hispanic/](https://censusreporter.org/topics/race-hispanic/) we decided to setup race codes according to [https://www.census.gov/programs-surveys/acs/guidance/which-data-tool/table-ids-explained.html]

Our race vector now contains the following:
```R
c("A","B","C","D","E","F","G")
```
Without H and I, when you add them up you get the total! H is white alone, not hispanic and I is hispanic and if you add them up they don't equal white alone.

### Marriage Data (using B12002)

### Group quarters (using B26001)

Initial search revealed that sex by age (B26101) is all NA ; marital status (B26104) is all NA; mobility (B26109) is all NA; ed_status (B26109) is all NA.
The table contains very small numbers except in 210100 and 100000 (6099 and 1586) - assuming all in GC not living with spouse, but every other combo possible.
#biggest thing to worry about is inmate population; other GC are not large, as far as I can tell

