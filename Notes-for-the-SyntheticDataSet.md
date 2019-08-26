## 1. Create Individuals

In general we are using the name and labels columns to extract the grouping factors (e.g. race, sex and age range). As a first step we pivot the original census tables from wide to long for all grouping factors and tracts.

### Sex, Age, Race (using B01001)

After reading about race distributions according to census [https://censusreporter.org/topics/race-hispanic/](https://censusreporter.org/topics/race-hispanic/) we decided to setup race codes according to [https://www.census.gov/programs-surveys/acs/guidance/which-data-tool/table-ids-explained.html]

The race variable is a nominal variable with the following categories:
```R
c("A","B","C","D","E","F","G")
```
Without H and I, when you add them up you get the total! H is white alone, not hispanic and I is hispanic and if you add them up they don't equal white alone. Hispanic or not is now encoded as a separate nominal variable.

Age is reported in age ranges.

To allow for better processing, the age ranges were reformatted as follows:
```R
c("0  to  5 years", "5  to  9 years", 
"10 to 14 years", "15 to 17 years", 
"18 to 19 years", "20 to 24 years", 
"25 to 29 years", "30 to 34 years", 
"35 to 44 years", "45 to 54 years", 
"55 to 64 years", "65 to 74 years", 
"75 to 84 years", "85 to 94 years")
```

The over 85 category will therefore not contain  anybody older than 94 years.

### Marriage Data (using B12002)

### Group quarters (using B26001)

Initial search revealed that sex by age (B26101) is all NA ; marital status (B26104) is all NA; mobility (B26109) is all NA; ed_status (B26109) is all NA.
The table contains very small numbers except in 210100 and 100000 (6099 and 1586) - assuming all in GC not living with spouse, but every other combo possible.
#biggest thing to worry about is inmate population; other GC are not large, as far as I can tell

