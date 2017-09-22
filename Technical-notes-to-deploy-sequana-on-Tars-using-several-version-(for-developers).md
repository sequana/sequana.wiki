On the cluster, we provide sequana within a conda environement. You can have all the versions installed and available. Even though by default the last one is picked up. 

However, we also expose sequana to users with the module system . Modules have a version (e.g. 0.9.10), which is could be we would like to expose several branches (the release and the develop). So, the two branches have the same version and this can be handle only by using a different module name.

So, here is what we do as a developer who wants to expose a sequana module.

Make sure you have initialise the conda environement:

   source /path_to_conda/bin/activate  /path_to_conda


For the master, clone the repo (master):

    git clone https://github.com/sequana/sequana.git sequana
    cd sequana
    python setup.py install

Then, in the modules path, create this file (with the appropriate version) and
add the module code in it with a link to the correct sequana code

    /pasteur/projets/policy01/Matrix/modules/sequana/0.9.10

For the develop, clone the repo (master) abd check out the appropriate branch:

    git clone https://github.com/sequana/sequana.git sequana
    cd sequana
    git checkout develop

Edit the setup.py and replace name="sequana" by e.g. name="sequana_develop" and then install the library

    python setup.py install

Finally, create your module using sequana_develop and the name for the module.

COnda info
==============
Tools are installed within a Conda environment but there are some caveats to be aware of.
We use Bioconda channel but the graphviz package will not work due to a glibc version. So we must install graphviz using the standard channel as follows:

    conda install --override-channels -c anaconda graphviz=2.38.0

Temporary directory
=========================
    # get the temporary directory to be used
    scontrol show conf | grep -i tmpfs
    # set this env variable before calling sequana on TARS
    export TMPDIR=/local/scratch/


