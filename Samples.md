# Sample

All examples here below have used following template as source file for anonimization :
![Source file](./assets/img/csv_org.png "Source file with all columns in clear text")

>**Note**:
>
>sha1 has been used as algorithm on various example in order to limit size of the hash value & improve visibility of the result in this Wiki site.

## Selection Parameters

Selection parameter provides possibility to select which columns of the source CSV file will be anonymized.

### All

**settings.yaml**

```yaml
Transform:
  Selection: All  
```

**Objective**: All columns of source file will be anonymized.

**Outcome**
![Result](./assets/img/csv_hashed_all.png "Result of Anonymization with ExclusionList")

### ExclusionList

**settings.yaml**

```yaml
Transform:
  Selection: ExclusionList
SelectionParameters:
  ExclusionList:        
  - CustomerKey
  - TotalChildren
```

**Objective**: All columns of source file will be anonymized **except** the one specified in the ExclusionList parameter.  

**Outcome**
![Result](./assets/img/csv_hashed_exclusion.png "Result of Anonymization with ExclusionList")

### InclusionList

**settings.yaml**

```yaml
Transform:
  Selection: InclusionList  
SelectionParameters:
  InclusionList:        
  - CustomerName
  - Address
  - AccountNumber
  - PhoneNumber
  - Email
```

**Objective**: **Only** the columns specified in the InclusionList parameter will be anonymized

**Outcome**
![Result](./assets/img/csv_hashed_inclusion.png "Result of Anonymization with InclusionList")

### ParameterFile

```yaml
Transform:
  Selection: ParameterFile  
```

and using a CSV parameter file with following content

|ColumnName|ToHash|
|---|---|
|CustomerKey|N|
|Gender|N|
|TotalChildren|N|
|City|N|
|AccountNumber|Y|
|PhoneNumber|Y|
|Email|Y|

>**Note**
>
>As you can see, some columns have been omitted compared to original source file. These columns will then NOT be present on the ouput file.
>This can be a technique to drop unnecesary columns from original source file.
>
>Note as well information during script execution:
>![Logging](./assets/img/csv_parameter_running_output.png "Logging during sript execution")

**Outcome**
![Result](./assets/img/csv_hashed_parameterfile.png "Result of Anonymization with ParameterFile")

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
> Doing this can be an interresting step in order to build you ParameterFile.csv file and decide which column to drop (for example in case of no or 1 single value in the entire file for a specific column)
>
><ins>Remark:</ins>
>
>In case OverviewFile is false & Algorithm is null, then default algorithm will be set (blake2s) & anonymization will be processed.

## KeepColumnName: false

## KeepOriginalValues: true

## Transform Algorithm

## Transform Salt
