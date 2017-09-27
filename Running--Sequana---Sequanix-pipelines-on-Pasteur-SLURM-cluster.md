## Connection and lauching sequanix:

If you want to use Sequanix on the cluster, you must allow the graphical connection. When connecting via a SSH, you need to add -X option:

    ssh -X your.cluster.name

Once connected, load this module:

    module load sequana/0.5.1

You may start sequanix but need to use the --x11 argument:

    srun --x11 sequanix

If you have a dedicated node, you may use something like:

    srun --qos biomics -A biomics -p dedicated --x11 sequanix

## FAQS

### missing x11

If you forget the --x11 option

    srun sequanix 

You will get this error:

    QXcbConnection: Could not connect to display localhost:40.0
    srun: error: tars-202: task 0: Aborted
