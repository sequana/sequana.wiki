Proposal
===========

First, one need to initialise a pipeline

    sequana --init <pipeline name>

By default, this copy the relevant Snakefile locally. In addition the default config file is copied.

Then:

    sequana --run <pipeline name>.rules

Note the .rules 

Information about a given pipeline can be obtained using 

    sequana --info <pipeline name>

The config file has input such as file1, file2, project name that must be filled by the user. This is true for all pipelines right now. one could imagine something more difficult to handles such as glob of files. 

For now, we can provide the files and project names as parameters so that the config file is update automatically. This means the config file should be a kind of template ? The --wkdir may be replaced by the name of the project maybe. This could be nice to perform a bunch of test on the same files ?

    sequana --run <pipeline name>  --file1 <FILE1> --file2 <FILE2> --param1 10
    sequana --run <pipeline name>  --file1 <FILE1> --file2 <FILE2> --param1 20



You then enter in the directory and type


    sequana --run ++ any snakemake option

Behind the scene, we run a script that launch 

snakemake --stats stats.txt -s <pipeline_name> ++ any snakemake option provided










