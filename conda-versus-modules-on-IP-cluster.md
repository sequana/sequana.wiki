Conda environment:

This will create the conda directory in your home:
```
conda create --name conda_tars python=3.5
```

This command will create the env where you want:

```
srun --qos fast conda create  python=3.5 -p /pasteur/projets/policy01/Biomics/conda_tars
```

Then, start your newly create environment:

```
source conda_tars//bin/activate  /pasteur/projets/policy01/Biomics/conda_tars/
```

```
conda install bwa
```

module load bwa/0.7.15
