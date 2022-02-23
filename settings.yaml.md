# Configuration using settings.yaml

## Overview

To set configuration options, create a file called **settings.yaml** and place in the same directory as the **csv_anonymizer.py** script.

As YAML has a better 'human' readability than json and looks more user-friendly, it has been chosen to use that format as configuration file for this script.

The configuration file is strucured in 5 different sections containing parameters related to a specific topic. See here after an overview of the possible parameters per section :

| Section                   | Parameter                                 | type      | default value | possible values   |
| :-------------------------|:------------------------------------------|:----------|:--------------|:------------------|
| [Console](#console)       | [Banner](#banner)                         | text      | "random"      | null, 'random', \<number\> |
|                           | [ColoredOutput](#coloredoutput)           | boolean   | true          | true, false       |
|                           | [Debug](#debug)                           | text      | verbose       | (not defined yet) |
| [Source](#source)         | [CSVFile](#csvfile)                       | path      | null          | null, \<file path\> |
|                           | [CSVSeparator](#csvseparator)             | 1 char    | ;             | (free text. usual values are ';' or ',' or '\t' or '\|') |
| [Output](#output)         | [CSVLocation](#csvlocation)               | path      | null          | null, \<folder path\> |
|                           | [CSVSeparator](#csvseparator)             | 1 char    | null          | (free text. usual values are ';' or ',' or '\t' or '\|') |
|                           | [OverviewFile](#overviewfile)             | boolean   | false         | true, false       |
|                           | [FileNameSeparator](#filenameseparator)   | text      | \_            | (free text)       |
|                           | [FileNameTimeStamp](#filenametimestamp)   | boolean   | true          | true, false       |
| [Transform](#transform)   | [Algorithm](#algorithm)                   | text      | blake2s       | blake2s, blake2b, md5, sha1, sha224, sha256, sha384, sha512, sha3_224, sha3_256, sha3_384, sha3_512, length, index |
|                           | [Salt](#salt)                             | text      | null          | null, (free text) |
|                           | [KeepOriginalValues](#keeporiginalvalues) | boolean   | false         | true, false       |
|                           | [KeepColumnName](#keepcolumnname)         | boolean   | true          | true, false       |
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

This script is using a specific library named **colorama** in order to display some text in colors in a terminal/command prompt (banner, error message, etc). In case you encounter issue with this on your ssystem, or you simply don't want to have some colored text during execution, put the value to **false**.

<ins>Sample banner without color :</ins>

![Banner not colored](./assets/img/banner_no_color.png "Banner not colored")

### Debug

Note yet applicable.

## Source

The Source section contains information related to the CSV file to be transformed / analyzed.

### CSVFile

xxx

### CSVSeparator

xxx

## Output

The Output section contains parameters location and nomenclature of CSV generate as result of this anonymization script.

### CSVLocation

xxx

### CSVSeparator

xxx

### OverviewFile

xxx

### FileNameSeparator

xxx

### FileNameTimeStamp

xxx

## Transform

The Transform section proposed parameters on how to transform source file (hash function & salt) to apply on which part of the source file.

### Algorithm

xxx

### Salt

### KeepOriginalValues

xxx

### KeepColumnName

xxx

### Selection

xxx

## SelectionParameters

The SelectionParameters section contains parameters to precise the list of fields from source file to be anonymized or excluded from the anonymization process.

### ExclusionList

xxx

### InclusionList

xxx

### ParameterFile

- CSVFile: xxx
- CSVSeparator: xxx
