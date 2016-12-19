## Snakefile rule

Strict

* A rule must be uniquely named and stored in sequana/rules or sequana/pipelines if it is a pipeline
* The rule must be stored in a directory and its filename must be identical to the directory's name . Its extension must be *.rules*


## others
* the special name "report" may not be used

* all data required by a report must be saved in a json file called after the rule so that it can then be used in a dedicated report
* report must be named after the rule. This will ensure that when clicking on the dag, we do not need to know the name of the report.



## Config file
Minimalist config file to be compatiable with sequana standalone must contain:

    input_directory:
    input_extension:
    input_pattern:
    input_samples:
        - file1: 
        - file2

If this is found:

    requirements: ['file_require']

The files in the list will be copied locally when initialisin the pipeline with 

    sequana --pipeline myworkflow

Boolean are very permissive. One can use:

   true|True|TRUE|false|False|FALSE
   yes|Yes|YES|no|No|NO
   on|On|ON|off|Off|OFF

## naming convention

limit hardcoded names. Every should be abstracted:

    rule great:
        input: __great__input
        output: __great__output
        shell: "run something"

## docstring

    rule example:
         """Short title on one line

         Description:
             indented description on several lines
             if needed

         :param input: provide the names of the input variables + explanation
         :return: provide the names of the output variables + explanation
         :third-party executables: pigz, bwa, whatever is used in the run/shell section

         Config requirements:
             - name + comments/explanation 

         """

### Pipelines

a pipeline is stored in sequana/pipelines as a directory. In the directory, you should have at least 5 files. 
One is compulsary: the pipeline itself named after the directory. For instance, the quality_control pipeline is stored in ./quality_control/ and contains:
* quality_control.rules a snakefile 
* README.rst
* requirements.txt included in README.rst
* config.yaml
* dag.png

* The pipeline must set the output so that the output of a rule is stored in a directory with the name of the rule

### snakefile
Must contain a list of clickable link in the dag. By defautl none are clickable except the report_something
