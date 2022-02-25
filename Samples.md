# Sample

All examples here below have used following template as source file for anonimization :
![Source file](./assets/img/csv_org.png "Source file with all columns in clear text").

>**Note**:
>
>sha1 has been apply on various exemple in ordere to limit size of the hash value & improve visibility of the result.

## Selection Parameters

Selection parameter provide possibility to select which columns of the source CSV file wil be anonymized.

### All

**settings.yaml**

```yaml
Transform:
  Selection: All  
```

**Objective**: All columns of source file will be anonymized.

**Outcome**
![Result](./assets/img/csv_hashed_all.png "Result of Anonimization with ExclusionList").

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
![Result](./assets/img/csv_hashed_exclusion.png "Result of Anonimization with ExclusionList").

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
![Result](./assets/img/csv_hashed_inclusion.png "Result of Anonimization with InclusionList").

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
>As you can see in this parameters we have omiited some columns from the original source file. These one will not be present on the ouput file.
>This is a technique to drop some unnecesary columns from an export file

**Outcome**
![Result](./assets/img/csv_hashed_parameterfile.png "Result of Anonimization with ParameterFile").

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
