# Sample

All examples here below have used following template as source file for anonimization :
![Source file](./assets/img/csv_org.png "Source file with all columns in clear text").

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
