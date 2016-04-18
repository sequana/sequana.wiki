## Snakefile rule


* A rule must be uniquely named and stored in sequana/rules
* outputs must be placed in a directory that is named after the rule
* same for logs
* all data required by a report must be saved in a json file called after the rule so that it can then be used in a dedicated report
* report must be named after the rule. This will ensure that when clicking on the dag, we do not need to know the name of the report.

## config file

If this is found:

    requirements: ['file_require']

The files in the list will be copied locally when inititiating the pipelines with 

    sequana --init

## Snakefile rules

Create a directory in  ./rules (e.g. myrule1) . In te directory name the snakefile myrule1.rules


## naming convention

to improve readibility, variable found in the config should be capitalized.


