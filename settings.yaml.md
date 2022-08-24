# Configuration using settings.yaml

## Overview

To set configuration options, create a file named **settings.yaml** and place in the same directory as the **csv_anonymizer.py** script.

As YAML has a better 'human' readability than json and looks more user-friendly, it has been chosen to use that format as configuration file for this script.

The configuration file is structured in 5 different sections containing parameters related to a specific topic. See here after an overview of the possible parameters per section :

| Section                   | Parameter                                 | type      | default value | possible values   |
| :-------------------------|:------------------------------------------|:----------|:--------------|:------------------|
| [Console](#console)       | [Banner](#banner)                         | text      | "random"      | null, 'random', \<number\> |
|                           | [ColoredOutput](#coloredoutput)           | boolean   | true          | true, false       |
|                           | [Debug](#debug)                           | text      | verbose       | (not defined yet) |
| [Source](#source)         | [CSVFile](#csvfile)                       | path      | null          | null, \<file path\> |
|                           | [CSVSeparator](#csvseparator)             | 1 char    | ;             | (free text. usual values are ';' or ',' or '\t' or '\|') |
|                           | [ChunkSize](#chunksize)                   | integer   | 25000         | (any number \>0)  |
| [Output](#output)         | [CSVLocation](#csvlocation)               | path      | null          | null, \<folder path\> |
|                           | [CSVSeparator](#csvseparator)             | 1 char    | null          | (free text. usual values are ';' or ',' or '\t' or '\|') |
|                           | [OverviewFile](#overviewfile)             | boolean   | false         | true, false       |
|                           | [FileNameSeparator](#filenameseparator)   | text      | \_            | (free text)       |
|                           | [FileNameTimeStamp](#filenametimestamp)   | boolean   | true          | true, false       |
| [Transform](#transform)   | [Algorithm](#algorithm)                   | text      | blake2s       | blake2s, blake2b, md5, sha1, sha224, sha256, sha384, sha512, sha3_224, sha3_256, sha3_384, sha3_512, length, index |
|                           | [Salt](#salt)                             | text      | null          | null, (free text) |
|                           | [KeepOriginalValues](#keeporiginalvalues) | boolean   | false         | true, false       |
|                           | [KeepColumnName](#keepcolumnname)         | boolean   | true          | true, false       |
|                           | [ChunkOutput](#chunkoutput)               | boolean   | true          | true, false       |
|                           | [Selection](#selection)                   | text      | 'All'         | All, ExclusionList, InclusionList, ParameterFile |
| [SelectionParameters](#selectionParameters) | [ExclusionList](#exclusionlist)  | list | (empty)   | (free text)       |
|                           | [InclusionList](#inclusionlist)           | list      | (empty)       | (free text)       |
|                           | [ParameterFile](#parameterfile)           | path      | null          | \<file path\>     |

## Console

The Console section controls the look and feel related to the script execution.

### Banner

<ins>Possible values:</ins>

- **null**: no banner displayed at script execution.
- **\<number\>**: a number between 0 & 9 to choose your favorite banner and have only this one displayed with each script execution.
- **"random"**: display a different/random banner with script name & version at each execution of the script.
![Random Banner](./assets/img/banner_random.gif "Random Banner")

### ColoredOutput

This script is using a specific library named **colorama** in order to display some text in colors in a terminal/command prompt (banner, error message, etc.). In case you encounter issue with this on your system, or you simply don't want to have some colored text during execution, put the value to **false**.

<ins>Sample banner without color :</ins>

![Banner not colored](./assets/img/banner_no_color.png "Banner not colored")

### Debug

**Not yet applicable.**

Will be to determine the level of debugging information displayed during script execution.

## Source

The Source section contains information related to the CSV file to be transformed / analyzed.

### CSVFile

- **null**: you will be prompted during script execution to provide file location to apply anonymization.
- **\<file path>**: you will not be prompted & the script will use directly that file to apply anonymization. Can be useful in case you have a file with same name generated/updated recurrently.

### CSVSeparator

1 single character.
Determine the separator used in the "CSV" file.

Default value is the semi-column (**";"**).

<ins>Use cases:</ins>

- depending on regional settings, it can be **";"** or **","**.
- in case of a TSV file (Tab separated value), you can specify **"\\t"**.
- some files can also use some exotic separators like **"|"**, **"~"** or even a blank.

>**Note**:
>
> - In case of **wrong separator** specified, the source file specified could failed to load or can be loaded but will be considered having only 1 column (all data of the line as a single value).
>
> - In case a source file is loaded & detected having **only 1 column**, a warning message will be prompted asking if you want to proceed with anonymization. This is to offer the possibility to anonymize CSV effectively having 1 single column (so not really CSV but more list of values to be anonymized) or to highlight the fact the separator specified is probably not the correct one for this source file.

### ChunkSize
integer (positive number only).

Will process the entire source CSV File by chunk (subset) of x lines of data, x being the number specified for this parameter.

Reason to use chunk is when reading large CSV file.
This saves computational memory and improves the efficiency of the code.

>**Note**:
>
> - Header in not counted as part of the chunksize (so it is really 'x' line of DATA)
> - You may want adjust value based on file you are reading (number of columns) & available memory present on the computer running this script. 


## Output

The Output section contains parameter's location and nomenclature of CSV generate as result of this anonymization script.

### CSVLocation

Directory (not file name) where the output file(s) will be generated.
Default value (**null**) means the output location will be the same as the source file.

### CSVSeparator

Default value (**null**) will use same separator as the source file. Otherwise specify specific separator character for this output file.

You can specify a **different** separator (for example to change layout of the output from semi-column to comma).

### OverviewFile

Boolean. If **true**, generates a second file with some statistics **for each column** of the source file. This includes :

- Number of values provided (in order to see column with missing values).
- Number of unique values.
- The minimum length of value.
- The maximum length of value.
- The number of different lengths found.

### FileNameSeparator

Default value: "_".

Use as separator between different fields used to generate the output file name.

<ins>Examples:</ins>

standard separator "_":

- \<sourcefile\>\_hashed\_\<timestamp\>.csv
- \<sourcefile\>\_overview\_\<timestamp\>.csv
- pii_hashed_20220228_163359.csv
- pii_hashed.csv

Change to "-":

- \<sourcefile\>-hashed-\<timestamp\>.csv
- \<sourcefile\>-overview-\<timestamp\>.csv
- pii-hashed-20220228-163359.csv
- pii-hashed.csv

You can also use multiple characters. Example with "~+~":

- \<sourcefile\>~+~hashed~+~\<timestamp\>.csv
- \<sourcefile\>~+~overview~+~\<timestamp\>.csv
- pii~+~hashed~+~20220228~+~163359.csv
- pii~+~hashed.csv

### FileNameTimeStamp

Boolean. Determine if you want to include a timestamp in the filename generated (see sample here upper).

## Transform

The Transform section proposed parameters on how to transform source file (hash function & salt) to apply on which part of the source file.

### Algorithm

Hash function to apply to all columns to be anonymized.

Possible values:

- blake2s, blake2b, md5, sha1, sha224, sha256, sha384, sha512, sha3_224, sha3_256, sha3_384, sha3_512: anonymize field values using equivalent hash function (in combination with a [Salt](#salt) if value has been provided).
- length: provides length of each value instead of a hash (so in this case Salt is ignored & has no effect on the length calculation).
- index: not real hashing but instead an incremental value based on unique values found in the source file.

>**Note**
>
>- DO NOT USE 'index' if you need to apply anonymization to multiple CSV files with identical value as you will have different index depending on file (what is not the case with real hash algorithm).
>- 'index' can be useful if you want to reduce size of file generated & in case of a few different values have to be anonymized.

### Salt

Possible values : free text (of any length).

A salt is data that is used as an additional input to a one-way function that hashes data.

>**Note**:
>
> With this script, same Salt is applied to **all values** that needs to be anonymized.
> Goal is to prevent usage of rainbow table of standard hashing algorithms.
>
> Meanwhile, in context of analytics, we still need to have the possibility to correlate similar value in the dataset, reason why this is a **common salt** for the entire source file (and not a dedicate salt per field or column as it could be in the use case of password storage).

### KeepOriginalValues

Boolean.

If **true**, will keep original columns (values not hashed) in the output file & add an extra column with hashed value if requested to be hashed.

>**Note**:
>
>- Usage is more for debugging purpose or maybe if you want to build a translation table.
>- if set to true, parameter [KeepColumnName](#keepcolumnname) will be forced to **false**

### KeepColumnName

Boolean.

If set to **false**, will adapt the name of the column in the CSV header to reflect the [Algorithm](#algorithm) used for the hashing.

Example:

- "Col1" is renamed as "Col1_sha1"

### ChunkOutput
Boolean.

If set to **false**, will generate 1 single output file. Once processed, each chunk output will be added/appended to current output CSV file.

If set to **true**, will generate 1 distinct output file per chunk processed (see [ChunkSize](#chunksize)).

>**Note**:
>
> - if multiple files are generated, each of them will have a name suffix _chunk\<x\>.
> - OverviewFile will be chunked by default to insure integrity of statistics it contains.
> - in case of option **Algorithm: index**, ChunkOutput value **will be forced to true.** 
>
>   - Indeed, index value is recalculated when processing each chunk. 
>   - This means a value can have different indexes depending of chunk. 
>   - By creating multiple output files, we insure integrity of value inside a single file. 

### Selection

Precise the list of Columns from the source file you want to transform.

Possible values are:

- All: anonymize all columns of the source file (default).
- ExclusionList: anonymize all columns **except** the one specified as [ExclusionList](#exclusionlist) parameter under [SelectionParameters](#selectionparameters) section.
- InclusionList: anonymize **only** columns specified as [InclusionList](#inclusionlist) parameter under [SelectionParameters](#selectionparameters) section.
- ParameterFile: Take into consideration values specified in parameter file to decide which columns needs to be anonymized.

>**Note**:
>
>In case a column name is present on the source file and not referenced in the ParameterFile, this column will not be present in the result file.

## SelectionParameters

The SelectionParameters section contains parameters to precise the list of fields from source file to be anonymized or excluded from the anonymization process. The list that is taken into consideration depends on the [Selection](#selection) parameter specified under [Transform](#transform) section.  

### ExclusionList

List of all column names to keep with original value & not apply anonymization . A good example can be a date or timestamp. In fact, any non PII information.

Example:

```yaml
ExclusionList:
- non_pii_01
- non_pii_02
```

### InclusionList

List of all column names to be anonymized. Practically, all PII information.

Example:

```yaml
InclusionList:
- pii_01
- pii_02
```

### ParameterFile

- CSVFile: Location & file name of the parameter file (in CSV format). See [Sample](Samples) page for more details.
- CSVSeparator: Default value (**null**) will use same separator as the source file. Otherwise specify specific separator character for this parameter file.
