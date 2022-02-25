# Samples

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

## OverviewFile

**Objective**: Provide some general statistics on data **before** hashing. This can be interesting in case we need to do data quality analysis. It will be more limited that we data in clear, but gives already an indication on disparity of length foreach field (in case we expect a fixed length of value for some columns).  

**Outcome**

![Overview](./assets/img/csv_overview.png "Overview File")

>**Note**:
>
>In order to generate only the Overview file **without anonymizing data**, you can use following parameters:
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

When this parameter is set to false, script will change existing csv header to specify which column has been anonymized using which algorithm.  

**Outcome**

![ColumnName](./assets/img/csv_sha1_columnname.png "Change Column Names")

>**Note**:
>
>Columns not anonymized will not have their header modified (see column highlighted in green here in snapshot here above).

## KeepOriginalValues: true
Can be used for debugging purpose in order to have on the same file original value in clear text & his anonymized value in next column.

**Outcome**

![KeepOriginalValues](./assets/img/csv_hashed_keep_original_values.png "KeepOriginalValues")

>**Note**:
>
>KeepColumnName parameter is forced to value false in order to have different header for both columns).

## Transform Algorithm

## Transform Salt
