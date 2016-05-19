Proposal
===========

First, one need to initialise a pipeline

    sequana init <pipeline name>

By default, this create a directory named after the pipeline name. This behaviou can be overriden with --wkdir

    sequana init <pipeline name> --wkdir my_dir_name

By default, the pipeline (snakefile) is copied locally and a config file as well. The config file has input such as file1, file2, project name that must be filled by the user. This is true for all pipelines right now we one could imagine something more difficuly to handles such as glob of files. 

For now, we can provide the files and project names as parametres so that the config file is update automatically. This means the config file should be a kind of template ? The --wkdir may be replaced by the name of the project maybe. This could be nice to perform a bunch of test on the same files ?

    sequana init <pipeline name> --wkdir my_dir_name_1 --file1 <FILE1> --file2 <FILE2> --param1 10
    sequana init <pipeline name> --wkdir my_dir_name_2 --file1 <FILE1> --file2 <FILE2> --param1 20

This creates 2 directories with different config files. 

You then enter in the directory and type


    sequana run ++ any snakemake option

Behind the scene, we run a script that launch 

snakemake --stats stats.txt -s <pipeline_name> ++ any snakemake option provided










