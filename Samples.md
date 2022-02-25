# Sample

<style scoped>
table {
  font-family: "Courier New";
  font-size: 10px;
}
</style>

|CustomerKey|CustomerName|Gender|TotalChildren|Address|City|AccountNumber|PhoneNumber|Email|
|---|---|---|---|---|---|---|---|---|
|11001|Al Dente|M|2|3761 N. 14th St|Milano|IT60 X054 2811 1010 0000 0123 456|+1 7258554692|al.dente@gmail.com|
|11002|Anna Conda|F|3|2243 W St.|New Orleans|AE770200000021632195100|07256254672|anna.conda@hotmail.com|
|11003|Ben Zin|M|3|2243 W St.|New Orleans|AE770200000021632195100|07256254672|ben.zin@hotmail.com|
|11004|Carrie Cature|F|0|1825 Village Pl.|Anchorage|GB46SMBC40512500303484|(1)7258554692|carrie@myowncompany.com|
|11005|Crystal Claire|F|5|7553 Harness Circle|New York|BE68 5390 0754 7034|+32 473 255 123|cclaire@yahoo.com|

## Selection Parameters

### ExclusionList

### InclusionList

### ParameterFile

## Different CSV separator for source & outcome

## OverviewFile

xxx

>**Note**:
>
>In case you want to generate only the Overview File **without anonymizing data**, you can use following parameters
>
>```yaml
>Output:
>  OverviewFile: true
>Transform:
>  Algorithm: null     
>```
>
> Doing this can be an interresting step in order to build you ParameterFile.csv file and decide which column to drop (for example in case of no or 1 single value in the entire file for a specific column).
>
><ins>Remark:</ins>
>
>In case OverviewFile is false & Algorithm is null, then default algorithm will be set (blake2s) & anonymization will be processed.

## KeepColumnName: false

## KeepOriginalValues: true

## Transform Algorithm

## Transform Salt
