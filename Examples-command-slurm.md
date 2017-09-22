
Example of commands to be run on SLURM
===========================================

On a SLURM system, if you have a dedicated queue (here 'biomics'), and your individual tasks 
require 8 threads, then you should use:

     srun --qos biomics -A biomics -p dedicated snakemake -s quality_control.rules 
     --cluster "sbatch --mem 16000 -c 8" --jobs 48 --stats stats.txt

Here --jobs 48 means you can run 48 tasks (of 8 threads). This is typically the case if you have 24 samples. Indeed, 
this pipeline runs at most 2 tasks in parallel for one sample. 


