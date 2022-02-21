# Configuration using settings.yaml

## Overview

**settings.yaml** file is strucured in 5 different sections :

1. [Console](#console): Control the look and feel related to the script execution.
2. [Source](#source): CSV file to be transformed.
3. [Output](#output): Location of CSV transformed by this anonymization script.
4. [Transform](#transform): Scope of the transformation & how to transform (hash function & salt).
5. [SelectionParameters](#selectionparameters): to precise the list of fields from your source file you want to anonymize or exclude from the anonymization process.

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

----

xxx

### Banner

xxx

### ColoredOutput

xxx

### Debug

xxx

## Source

----

xxx

### CSVFile

xxx

### CSVSeparator

xxx

## Output

----

xxx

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

----

xxx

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

----

xxx

### ExclusionList

xxx

### InclusionList

xxx

### ParameterFile

- CSVFile: xxx
- CSVSeparator: xxx
