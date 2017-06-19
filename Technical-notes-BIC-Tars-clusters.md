
Tools are installed within a Conda environment but there are some caveats to be aware of.
We use Bioconda channel but the graphviz package will not work due to a glibc version. So we must install graphviz using the standard channel as follows:

    conda install --override-channels -c anaconda graphviz=2.38.0

Temporary directory
=========================
    # get the temporary directory to be used
    scontrol show conf | grep -i tmpfs
    # set this env variable before calling sequana on TARS
    export TMPDIR=/local/scratch/


conda from scratch
=======================

as usual but you need to set the full path of the activate executable

    source /home/..../condaenvs/py35/bin/activate py35

