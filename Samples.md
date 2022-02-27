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

**Objective**: Provide some general statistics on data **before** hashing. This can be interestring in case we need to do data quality analysis. It will be more limited that we data in clear, but gives already an indication on disparity of length foreach field (in case we expect a fixed length of value for some columns).  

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
> Doing this can be an interestring step in order to build a ParameterFile.csv file and decide which column to drop (for example in case of no or 1 single value in the entire file for a specific column)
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

When this parameter is set to false, script will change existring csv header to specify which column has been anonymized using which algorithm.  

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

You can choose various hashing function. Depending on your choice, the length of the transformed value will vary.
See here after a few examples:

#### sha1 (160 bits)

result is a string of 40 hexadecimal characters.

![sha1](./assets/img/csv_hashed_algo_sha1.png "sha1")

#### blake2s (256 bits)

result is a string of 64 hexadecimal characters.

![blake2s](./assets/img/csv_hashed_algo_blake2s.png "blake2s")

#### sha3_256 (256 bits)

result is a string of 64 hexadecimal characters.

![sha3_256](./assets/img/csv_hashed_algo_sha3_256.png "sha3_256")

#### sha3_384 (384 bits)

result is a string of 96 hexadecimal characters.

![sha3_384](./assets/img/csv_hashed_algo_sha3_384.png "sha3_384")

#### sha3_512 (512 bits))

result is a string of 128 hexadecimal characters.

![sha3_512](./assets/img/csv_hashed_algo_sha3_512.png "sha3_512")

>**Note**
>
> Other algorithms are proposed that are not really hashing algorithms but are also transforming original data:
>
>#### index
>
> This one refer to the index of the value in the file. This means this can change from one file from an other depending of order/presence of data.
>
>![index](./assets/img/csv_hashed_algo_index.png "index")
>
>#### length
>
> Calculate the length of each value instead of hashing. Can be interrestring to run as extra report after anonimization in case you need to perform also some data quality analysis.
>
>![length](./assets/img/csv_hashed_algo_length.png "length")
>

## Transform Salt

You can specify a salt (let's say a 'password' of your choice) in order to modify the default hash value provided by hashing algorithm for a value. This is to prevent "rainbow attack" against your anonymized data (at the moment the salt/password is unknow for the attacker).
The salt can be used for any hash functions (note that it will not affect algorithm length nor index). Here after, you can see the hash value is different for the same original value & same algorithm :

#### sha1 (no salt)

![sha1](./assets/img/csv_hashed_algo_sha1.png "sha1 no salt")

#### sha1 (salt = test)

![sha1_salted](./assets/img/csv_hashed_algo_sha1_salted.png "sha1 salted")

>**Note**
>
> **Same Salt is applied for the entire file.** This means that identical values will have the same hash value. This is indeed something required in order to do some analytics afterwards.
Example of identical values & hashes :
>
>![hash_same_value](./assets/img/csv_hashed_same_values.png "hashes with same values")
>
