# Sample

All examples here below have used following template as source file for anonymization :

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

and using a CSV parameter file with following content:

![ParameterFile](./assets/img/csv_parameter_file.png "ParameterFile Content")

>**Note**
>
>In this scenario, some columns have been omitted compared to original source file. These columns will then NOT be present on the output file.
>This can be used a technique to drop unnecessary columns from original source file.
>
>Note as well information during script execution:
>
>![Logging](./assets/img/csv_parameter_running_output.png "Logging during script execution")

**Outcome**

![Result](./assets/img/csv_hashed_parameterfile.png "Result of Anonymization with ParameterFile")

## Different CSV separator for source & outcome

## OverviewFile

xxx

>**Note**:
>
>In case you want to generate only the Overview File **without anonymizing data**, you can use following parameters
>
>**settings.yaml**
>
>```yaml
>Output:
>  OverviewFile: true
>Transform:
>  Algorithm: null     
>```
>
> Doing this can be an interesting step in order to build a ParameterFile.csv file and decide which column to drop (for example in case of no or 1 single value in the entire file for a specific column)
>
>In case of:
>
>**settings.yaml**
>
>```yaml
>Output:
>  OverviewFile: false
>Transform:
>  Algorithm: null     
>```
>
>In this scenario, as no overview file needs to be generated, anonymization will then be processed with algorithm set to default value (blake2s).

## KeepColumnName: false

## KeepOriginalValues: true

## Transform Algorithm

## Transform Salt
